# Monitor Plugin Specification

## Purpose
Define the observable behavior of the Thunder Monitor plugin: resource monitoring, enforcement and restart policy of other plugins, its HTTP/JSON-RPC APIs, and its build-time configuration.

## Overview
The Monitor plugin is a Thunder (WPEFramework) plugin that watches a configured list of other plugins ("observables"). It samples their memory and operational state through `Exchange::IMemory`, keeps min/max/average/last statistics, deactivates a plugin that is not operational or exceeds its memory limit, and optionally reactivates it under a windowed restart limit. It exposes results and controls over HTTP (`IWeb`) and JSON-RPC, and suspends itself during deep sleep.

This spec describes the behavior implemented in `plugin/` (plugin API version 1.1.0). Where the code differs from `ARCHITECTURE.md` / `PRODUCT.md`, the code is authoritative and the difference is listed under Known Gaps.

## Description
- Plugin class `Monitor` implements `PluginHost::IPlugin`, `PluginHost::IWeb`, `PluginHost::JSONRPC`.
- Inner class `Monitor::MonitorObjects` implements `IPlugin::INotification` and `IPlugin::ILifeTime`. It owns an `unordered_map<callsign, MonitorObject>` and a single worker-pool job that evaluates all observables.
- `MonitorObject` holds per-observable intervals, memory threshold, restart settings, the `IMemory` source and the measurement history.
- Default callsign is `Monitor` (`Monitor.conf.in`, kept for backwards compatibility).
- Units: `memory` and `operational` config values are intervals in **seconds** (converted internally to microseconds); `memorylimit` is in **KiB** (multiplied by 1024 to bytes) and is compared against **resident** memory.

## Requirements

### Requirement: Observable configuration
The plugin SHALL read its configuration from the plugin config line as an `observables` array. Each entry SHALL support `callsign`, `memory` (memory sampling interval, s), `memorylimit` (KiB), `operational` (signed integer) and optional `restart` (`window` in s, `limit` count).

#### Scenario: Entry with an interval is monitored
- **WHEN** an entry has a non-zero memory interval or a non-zero `operational` value
- **THEN** a monitor object is created for its callsign

#### Scenario: Entry without any interval is ignored
- **WHEN** an entry has `memory` = 0 (or absent) and `operational` = 0 (or absent)
- **THEN** no monitor object is created for that callsign

#### Scenario: Negative operational value means observe only
- **WHEN** `operational` is negative
- **THEN** its absolute value is used as the operational check interval
- **AND** the observable is never automatically restarted

#### Scenario: Restart settings default
- **WHEN** an entry has no `restart` object
- **THEN** restart window and limit are 0

### Requirement: Plugin lifecycle
On `Initialize` the plugin SHALL parse its config, record the URL prefix length, open the observer with the configured entries, register the observer as a plugin notification sink with the shell (so already-active plugins are reported), register JSON-RPC methods, and return an empty string. On `Deinitialize` the plugin SHALL unregister JSON-RPC methods and the observer, unregister from and release PowerManager, close the observer and clear its service reference.

#### Scenario: Initialization succeeds
- **WHEN** Thunder activates the Monitor plugin
- **THEN** `Initialize` returns an empty string and the observer job is submitted

#### Scenario: Deinitialization releases resources
- **WHEN** Thunder deactivates the Monitor plugin
- **THEN** the pending job is revoked, all monitor objects are cleared and their `IMemory` references released

### Requirement: Observable activation tracking
The observer SHALL, when a monitored callsign is activated, query the plugin for `Exchange::IMemory`, store it as the sample source (holding a reference), mark the object active, and submit the evaluation job unless paused. The observer SHALL clear the source and mark the object inactive when the plugin is deinitialized. Lifecycle updates SHALL be guarded by a generation counter so a stale update cannot overwrite a newer one.

#### Scenario: Observable provides IMemory
- **WHEN** a monitored plugin that implements `IMemory` is activated
- **THEN** the object becomes active and operational and sampling starts

#### Scenario: Observable does not provide IMemory
- **WHEN** a monitored plugin without `IMemory` is activated
- **THEN** the object is active but has no source, is reported not operational, and no evaluation takes place for it

#### Scenario: Observable deinitialized
- **WHEN** a monitored plugin is deinitialized
- **THEN** its source is released and it is skipped by the evaluation job

### Requirement: Periodic evaluation
A single job SHALL evaluate all active observables on a shared time base. The per-object tick is the greatest common divisor of its operational and memory intervals. Operational state SHALL be checked (`IMemory::IsOperational`) every operational interval and memory SHALL be sampled (`Resident`, `Allocated`, `Shared`, `Processes`) every memory interval. The job SHALL reschedule itself for the earliest next slot and SHALL stop rescheduling when no observable is active.

#### Scenario: Memory sample recorded
- **WHEN** a memory interval elapses for an active observable with a source
- **THEN** resident, allocated, shared and process values are added to its measurement statistics

#### Scenario: Memory limit exceeded
- **WHEN** `memorylimit` is non-zero and sampled resident memory (bytes) is greater than `memorylimit * 1024`
- **THEN** the evaluation result includes EXCEEDED_MEMORY

#### Scenario: Not operational
- **WHEN** `IsOperational()` returns false at an operational check
- **THEN** the evaluation result includes NOT_OPERATIONAL

### Requirement: Enforcement action
When evaluation reports NOT_OPERATIONAL or EXCEEDED_MEMORY, the observer SHALL deactivate the offending plugin with reason `MEMORY_EXCEEDED` (if memory was exceeded, otherwise `FAILURE`). It SHALL log the forced shutdown, send a Thunder notification message `{"callsign", "action": "Deactivate", "reason"}`, emit the JSON-RPC `action` event with action `Deactivate`, and submit a deactivation job to the worker pool.

#### Scenario: Memory exceeded
- **WHEN** an observable exceeds its memory limit
- **THEN** it is deactivated with reason `MEMORY_EXCEEDED` and an `action` event with action `Deactivate` is sent

#### Scenario: JSPP failure telemetry
- **WHEN** telemetry logging is compiled in, the plugin callsign is `JSPP` and the reason is `FAILURE`
- **THEN** telemetry event `SYST_INFO_JSPPShutdown` is sent with value 1

### Requirement: Automatic restart with windowed limit
When an observable that permits restarts (`operational` >= 0) is deinitialized with reason `MEMORY_EXCEEDED` or `FAILURE` and the monitor is not paused, the observer SHALL decide whether to reactivate it using its restart window and limit. If a restart is allowed it SHALL send a notification message with action `Activate` and reason `Automatic`, emit an `action` event (`Activate`, `Automatic`), and submit an automatic activation job. If the limit is exhausted it SHALL emit an `action` event with action `StoppedRestaring` and not reactivate.

#### Scenario: Restart permitted
- **WHEN** a restart-capable observable fails and the restart policy allows it
- **THEN** the plugin is reactivated automatically and an `Activate`/`Automatic` event is emitted

#### Scenario: Restart limit reached
- **WHEN** the restart policy rejects a restart
- **THEN** the plugin is not reactivated, an event with action `StoppedRestaring` and reason "<limit> attempts failed within the restart window" is emitted, and the restart counter is reset

#### Scenario: Unlimited restarts
- **WHEN** the restart limit is 0
- **THEN** restarts are never rejected

#### Scenario: Reason does not qualify
- **WHEN** a restart-capable observable is deinitialized for any reason other than `MEMORY_EXCEEDED` or `FAILURE`
- **THEN** no restart is attempted

#### Scenario: Window semantics
- **WHEN** a failure occurs while the restart window is still open, or the window is 0
- **THEN** it counts against the current window
- **AND** when a failure occurs with no open window, a new window of `window` seconds starts, the counter is 0 and the restart is allowed

### Requirement: Statistics collection
For each of allocated, resident, shared and process count the plugin SHALL maintain min, max, average and last values plus a sample count. `HasMeasurements` SHALL be true once any measure has at least one sample. Resetting an observable SHALL clear all of its statistics.

#### Scenario: Reset clears statistics
- **WHEN** statistics are reset for a callsign
- **THEN** subsequent snapshots report no measurements until new samples arrive

### Requirement: JSON-RPC interface
The plugin SHALL register the following on its JSON-RPC dispatcher (types from `JsonData::Monitor`):
- property `status` with optional index (callsign): returns an array of `InfoInfo` (observable, restart `{limit, window}` only when the observable is restart-capable, measurements with allocated/resident/shared/process each `{min,max,average,last}`, `operational`, `count`). Empty index returns all observables, including those without measurements; an unknown callsign returns an empty array.
- method `restartlimits` (`callsign`, `restart{window,limit}`): updates restart settings; returns `ERROR_NONE`.
- method `resetstats` (`callsign`): resets statistics and returns the pre-reset `InfoInfo` for that callsign; returns `ERROR_NONE`.
- event `action` (`callsign`, `action`, `reason`).

#### Scenario: Query one observable
- **WHEN** `status@<callsign>` is requested for a monitored callsign
- **THEN** a single-element array is returned

#### Scenario: Reset a monitored plugin
- **WHEN** `resetstats` is called with a monitored callsign
- **THEN** the response holds the statistics prior to reset and the stored statistics are cleared

#### Scenario: Unknown callsign
- **WHEN** `restartlimits` or `resetstats` is called with a callsign that is not monitored
- **THEN** `ERROR_NONE` is returned and nothing changes (`resetstats` leaves the response empty)

### Requirement: HTTP interface
The plugin SHALL serve the following under its web prefix, parsing request bodies for PUT and POST as `Monitor::Data` JSON:
- `GET /` returns a JSON array of `Data` (`name`, `measurment`, `observable`, `restart`) for observables that have measurements, when at least one observable is configured.
- `GET /<callsign>` returns the measurement object for that callsign when it has measurements.
- `PUT /<callsign>` resets statistics and returns the pre-reset measurement object.
- `POST /` with a body updates restart `window` and `limit` for the `observable` named in the body.
Any other verb/path combination, or a POST without a body, SHALL return `400 Bad Request` with message " could not handle your request.".

#### Scenario: List all
- **WHEN** `GET /` is requested and observables have measurements
- **THEN** status is 200 with `Content-Type: application/json` and a JSON array body

#### Scenario: Unknown or unmeasured callsign
- **WHEN** `GET` or `PUT` targets a callsign that is not monitored or has no measurements
- **THEN** the response is 200 "OK" with JSON content type and no body

#### Scenario: Restart limits via POST
- **WHEN** a POST body names an observable with `restart{window,limit}`
- **THEN** those limits are applied and the response is 200 with no body
- **AND** if `restart` is absent from the body, window and limit are set to 0

#### Scenario: Unsupported request
- **WHEN** a DELETE request is received
- **THEN** the response is 400

### Requirement: PowerManager deep-sleep integration
When the `org.rdk.PowerManager` plugin is activated the Monitor SHALL obtain its `IPowerManager` by callsign through its own shell, register an `IModeChangedNotification`, read the initial power state, and pause monitoring if the state is `POWER_STATE_STANDBY_DEEP_SLEEP`, otherwise resume. On a power mode change, the Monitor SHALL pause when the new state is deep sleep and resume when leaving deep sleep. Pausing SHALL revoke the evaluation job and suppress evaluation, enforcement and restarts. Resuming SHALL refresh every observable's source and active flag from the shell and resubmit the job. When PowerManager is deactivated the Monitor SHALL only unregister its notification; the interface reference is released in `Deinitialize`.

#### Scenario: Enter deep sleep
- **WHEN** the power state changes to deep sleep
- **THEN** monitoring is paused and no observable is deactivated or restarted

#### Scenario: Leave deep sleep
- **WHEN** the power state changes from deep sleep to another state
- **THEN** observable state is refreshed from the shell and evaluation resumes

#### Scenario: PowerManager restarted
- **WHEN** PowerManager is activated again and a previous reference is held
- **THEN** the old reference is released and a new registration is made

#### Scenario: Subscription failure
- **WHEN** the PowerManager interface cannot be obtained or registration fails
- **THEN** a warning is traced and the Monitor continues without power-state awareness

### Requirement: Build-time configuration
The build SHALL generate the plugin configuration from `Monitor.conf.in` using CMake cache options: `PLUGIN_MONITOR_AUTOSTART`, `PLUGIN_MONITOR_STARTUPORDER`, per-plugin enable flags (`PLUGIN_MONITOR_OPENCDMI`, `_WEBKITBROWSER`, `_WEBKITBROWSER_APPS`, `_WEBKITBROWSER_RESIDENT_APP`, `_WEBKITBROWSER_UX`, `_WEBKITBROWSER_YOUTUBE`, `_SYSTEMAUDIOPLAYER`, `_AMAZON`, `_COBALT`, `_NETFLIX`, `_OUTOFPROCESS`, `_TESTUTILITY`, `_NETWORKMANAGER`, `_CLONED_APPS`), per-plugin `*_MEMORYLIMIT` options (default 614400 KiB), and `PLUGIN_MONITOR_INSTANCES_LIST` for extra instances.

#### Scenario: Default observable settings
- **WHEN** a built-in observable is enabled
- **THEN** it is configured with memory interval 5 s, operational interval 1 s and restart window 60 s / limit 3 (NetworkManager: limit 60)

#### Scenario: NetworkManager default
- **WHEN** the build is configured without overrides
- **THEN** `org.rdk.NetworkManager` is monitored

#### Scenario: Instance list entry
- **WHEN** `PLUGIN_MONITOR_INSTANCES_LIST` contains `callsign,memoryinterval,memorylimit,operational,restartwindow,restartlimit`
- **THEN** an observable is added, with memory settings only if `memoryinterval` != 0 and a restart object only if `restartlimit` != 0

#### Scenario: Malformed instance list entry
- **WHEN** an entry does not have exactly 6 fields, has an empty callsign, or a non-integer numeric field
- **THEN** configuration generation prints an error and exits with status 1

#### Scenario: Cloned apps
- **WHEN** `PLUGIN_MONITOR_CLONED_APPS` is enabled
- **THEN** SearchAndDiscovery, HtmlApp-0..3, LightningApp-0..3, Cobalt-0, Netflix-0 and JSPP are monitored observe-only (`operational` = -1)

## Architecture / Design
High-level architecture diagram:
```
 Thunder PluginHost
   |  IPlugin::INotification (Activated / Deinitialized)
   v
 Monitor (IPlugin, IWeb, JSONRPC)
   |-- Config (observables[])
   |-- MonitorObjects (job on worker pool)
   |      `-- map<callsign, MonitorObject>  --IMemory--> observed plugin
   `-- PowerManagerNotification --> Pause()/Resume()
```

Component to code mapping:

| Component | Responsibility | Code |
|---|---|---|
| `Monitor` | Plugin entry point; HTTP transport (`IWeb`), JSON-RPC transport, PowerManager handling | `plugin/Monitor.h`, `plugin/Monitor.cpp` |
| JSON-RPC layer | `status`, `restartlimits`, `resetstats`, `action` | `plugin/MonitorJsonRpc.cpp` |
| `Monitor::Config` / `Config::Entry` | Parses `observables[]` from the plugin config line | `plugin/Monitor.h` |
| `Monitor::MonitorObjects` | Notification sink, evaluation job, enforcement and restart decisions | `plugin/Monitor.h` |
| `MonitorObjects::MonitorObject` | Per-observable intervals, thresholds, restart state, `IMemory` source | `plugin/Monitor.h` |
| `Monitor::MetaData` / `Monitor::Data` | Measurement storage and its JSON representation for HTTP | `plugin/Monitor.h` |
| `Monitor::PowerManagerNotification` | Deep-sleep pause/resume trigger | `plugin/Monitor.h`, `plugin/Monitor.cpp` |
| Module declaration | Thunder module name | `plugin/Module.h`, `plugin/Module.cpp` |
| Build/config generation | CMake options and `Monitor.conf.in` | `plugin/CMakeLists.txt`, `plugin/Monitor.conf.in` |
- Evaluation runs on one worker-pool job; per-object counters are touched only there. Shared fields (`_nextSlot`, restart window/limit, `_operational`, `_active`) are atomics; source and measurements are guarded by `_adminLock`; source swaps by `_lifecycleLock` with a generation counter.
- Pause/Resume use an atomic flag checked throughout `Dispatch`.
- JSON bodies are allocated from `Core::ProxyPoolType` pools.

## External Interfaces
- HTTP and JSON-RPC as above; JSON-RPC types from `interfaces/json/JsonData_Monitor.h`.
- Consumes `Exchange::IMemory` (observed plugins), `Exchange::IPowerManager` (`org.rdk.PowerManager`), `PluginHost::IShell`.
- Emits Thunder notification JSON messages and the JSON-RPC `action` event.
- Optional telemetry: `t2_event_d` (`telemetry_busmessage_sender.h`) when `ENABLE_TELEMETRY_LOGGING` is defined.

### JSON-RPC API reference
Source of the parameter descriptions: `MonitorPlugin.md` (generated Thunder API documentation), cross-checked against `plugin/MonitorJsonRpc.cpp`. Methods are addressed as `Monitor.<method>` (versioned form `Monitor.1.<method>`).

Plugin configuration options (from `MonitorPlugin.md`):

| Name | Type | Description |
|---|---|---|
| callsign | string | Plugin instance name (default `Monitor`) |
| classname | string | Class name `Monitor` |
| locator | string | Library name `libWPEFrameworkMonitor.so` |
| autostart | boolean | Start the plugin automatically with the framework |

Common types used below:
- `measurement` object: `min`, `max`, `average`, `last` (numbers).
- `restart` object: `limit` (number, max restarts; default 0 when omitted) and `window` (number, seconds within which failures count toward the limit; default 0 when omitted).
- `info` object: `observable` (string, callsign of the watched plugin), `restart` (restart object, populated only for restart-capable observables), `measurements` (object with `resident`, `allocated`, `shared`, `process` measurement objects, plus `operational` boolean and `count` number of measurements).

#### Method `restartlimits`
Sets new restart limits for a watched plugin.
- Parameters: `callsign` (string), `restart` (restart object).
- Result: `null` (always `ERROR_NONE`).

Example request / response:
```json
{ "jsonrpc": "2.0", "id": 42, "method": "Monitor.restartlimits",
  "params": { "callsign": "WebServer", "restart": { "limit": 3, "window": 60 } } }
```
```json
{ "jsonrpc": "2.0", "id": 42, "result": null }
```

#### Method `resetstats`
Resets memory and process statistics for one watched plugin.
- Parameters: `callsign` (string).
- Result: `info` object holding the measurements as they were before the reset.

Example request / response (abridged):
```json
{ "jsonrpc": "2.0", "id": 42, "method": "Monitor.resetstats", "params": { "callsign": "WebServer" } }
```
```json
{ "jsonrpc": "2.0", "id": 42, "result": {
    "measurements": {
      "resident":  { "min": 0, "max": 100, "average": 50, "last": 100 },
      "allocated": { "min": 0, "max": 100, "average": 50, "last": 100 },
      "shared":    { "min": 0, "max": 100, "average": 50, "last": 100 },
      "process":   { "min": 0, "max": 100, "average": 50, "last": 100 },
      "operational": true, "count": 100 },
    "observable": "WebServer", "restart": { "limit": 3, "window": 60 } } }
```

#### Property `status` (read-only)
Returns an array of `info` objects. The callsign is passed as the index, for example `Monitor.1.status@WebServer`; with no index all observed plugins are returned, and an invalid callsign yields an empty array.

Example request / response (abridged):
```json
{ "jsonrpc": "2.0", "id": 42, "method": "Monitor.status@WebServer" }
```
```json
{ "jsonrpc": "2.0", "id": 42, "result": [ {
    "measurements": { "resident": { "min": 0, "max": 100, "average": 50, "last": 100 },
                      "operational": true, "count": 100 },
    "observable": "WebServer", "restart": { "limit": 3, "window": 60 } } ] }
```

#### Notification `action`
Sent to registered clients when the Monitor acts on a plugin.
- Parameters: `callsign` (string), `action` (string: `Activate`, `Deactivate` or `StoppedRestaring` as emitted by the code), `reason` (string describing why the action was taken).

Example:
```json
{ "jsonrpc": "2.0", "method": "client.events.action",
  "params": { "callsign": "WebServer", "action": "Deactivate", "reason": "EXCEEDED_MEMORY" } }
```

### HTTP API reference
| Request | Result |
|---|---|
| `GET <prefix>/Monitor` | JSON array of `Data` (`name`, `measurment`, `observable`, `restart`) |
| `GET <prefix>/Monitor/<callsign>` | Measurement object: `allocated`, `resident`, `shared`, `process` (each `min`, `max`, `average`, `last`), `operational`, `count` |
| `PUT <prefix>/Monitor/<callsign>` | Resets statistics; returns the pre-reset measurement object |
| `POST <prefix>/Monitor` | Body `{ "observable": "<callsign>", "restart": { "window": <s>, "limit": <n> } }` sets restart limits |

## Performance
Sampling cost is one `IMemory` query set per observable per interval; the job reschedules to the nearest next slot (+1 ms) and does not run when no observable is active or the monitor is paused.

## Security
- The plugin reads statistics from other plugins and can deactivate or reactivate monitored plugins only per its configuration.
- HTTP/JSON-RPC access control is delegated to Thunder's security configuration; the plugin itself performs no authentication.
- Callsigns from requests are only used as map keys.

Threat analysis:
- Any caller that can reach the HTTP or JSON-RPC endpoint can reset statistics and change restart limits. A POST without `restart` sets limit 0, which removes the restart cap for that observable, so an unauthorized caller could cause unbounded restart loops.
- A caller cannot directly deactivate a plugin through this plugin's API; deactivation happens only from the configured memory and operational checks.

Security requirements:
- The plugin SHALL rely on Thunder's security token / ACL mechanism for authorizing HTTP and JSON-RPC calls; deployments SHALL NOT expose `restartlimits`, `resetstats` or the HTTP PUT/POST endpoints to untrusted callers.
- The plugin SHALL NOT take any action on plugins that are not listed in its `observables` configuration.
- Request-supplied callsigns SHALL be treated as lookup keys only, never as commands or paths.

Validation: no security tests or audits exist in this repository; verification is by code review of `plugin/Monitor.cpp` and `plugin/MonitorJsonRpc.cpp`.

## Versioning & Compatibility
- Plugin API version 1.1.0 (`Monitor.cpp`); changelog in `plugin/CHANGELOG.md`.
- Built as C++17 shared library `${NAMESPACE}Monitor` against Thunder (`${NAMESPACE}Plugins`).
- Callsign `Monitor` is retained for backwards compatibility.

## Conformance Testing & Validation
_Not applicable — no tests exist in this repository (`Tests/` holds only build toolchain files and Copilot instruction files)._

## Known Gaps (non-normative)
Observed deviations of the implementation from its docs or from evident intent. They are recorded, not required.
- `MonitorObject::RegisterRestart` uses `_restartCount += _restartCount + 1`, so the counter goes 0, 1, 3, 7 instead of 0, 1, 2, 3, and the limit is reached earlier than "N restarts per window" suggests.
- The HTTP JSON key is spelled `measurment`; the event action is spelled `StoppedRestaring`.
- `Monitor::Information()` returns `nullptr` converted to `string` (undefined behavior if called).
- `ARCHITECTURE.md` and `PRODUCT.md` describe CPU usage, leak trend analysis, timeout protection and a `memory.limit` config shape; none is implemented. The `process` statistic is a process count from `IMemory::Processes()`, and the config keys are `memory` and `memorylimit`.
- A POST without `restart` resets window and limit to 0, which means unlimited restarts.
- Unknown callsigns return success with an empty result over both HTTP (200) and JSON-RPC (`ERROR_NONE`).
- Intervals are converted to microseconds in `uint32_t`, which overflows for intervals above about 4294 s.
- Restart limits can be set for observe-only observables, but have no effect there.
- `MonitorPlugin.md` documents the `action` value as `StoppedRestarting`, but the code emits `StoppedRestaring`.
- `MonitorPlugin.md` describes the `restartlimits` `callsign` parameter as the service "for which measurement snapshots are reset" (copy of the `resetstats` text); it actually selects the observable whose restart limits are updated.
- `MonitorPlugin.md` shows `EXCEEDED_MEMORY` as an example `reason`; the code sends the string form of the Thunder `IShell::reason` enumeration (`MEMORY_EXCEEDED` or `FAILURE`), whose exact text comes from Thunder.

## Covered Code
- plugin/Monitor.h:
    - Monitor
    - Monitor::Config
    - Monitor::Data
    - Monitor::MetaData
    - Monitor::PowerManagerNotification
    - Monitor::MetaData::HasMeasurements
    - Monitor::MetaData::AddMeasurements
    - Monitor::MonitorObjects
    - MonitorObjects::Open
    - MonitorObjects::Close
    - MonitorObjects::Pause
    - MonitorObjects::Resume
    - MonitorObjects::Activated
    - MonitorObjects::Deactivated
    - MonitorObjects::Deinitialized
    - MonitorObjects::Snapshot
    - MonitorObjects::Reset
    - MonitorObjects::Update
    - MonitorObjects::Refresh
    - MonitorObjects::Dispatch
    - MonitorObjects::AddElementToRespone
    - MonitorObject
    - MonitorObject::Evaluate
    - MonitorObject::RegisterRestart
    - MonitorObject::UpdateRestartLimits
    - MonitorObject::SetLifecycle
    - MonitorObject::SetLifecycleIfCurrent
    - MonitorObject::SetSource
    - MonitorObject::Retrigger
    - MonitorObject::IsActive
    - MonitorObject::Active
    - Monitor::PowerManagerActivated
    - Monitor::PowerManagerDeactivated
    - Monitor::UnregisterPowerManagerNotification
    - Monitor::ReleasePowerManager
    - Monitor::RegisterAll
    - Monitor::UnregisterAll
    - Monitor::endpoint_restartlimits
    - Monitor::endpoint_resetstats
    - Monitor::get_status
    - Monitor::event_action
    - status
    - guard
    - message
- plugin/Monitor.cpp:
    - jsonBodyDataFactory
    - jsonBodyParamFactory
    - jsonMemoryBodyDataFactory
    - Monitor::Initialize
    - Monitor::Deinitialize
    - Monitor::Information
    - Monitor::Inbound
    - Monitor::Process
    - Monitor::PowerManagerActivated
    - Monitor::PowerManagerDeactivated
    - Monitor::UnregisterPowerManagerNotification
    - Monitor::ReleasePowerManager
    - Monitor::PowerModeChanged
    - Monitor::PowerManagerNotification::OnPowerModeChanged
- plugin/MonitorJsonRpc.cpp:
    - Monitor::RegisterAll
    - Monitor::UnregisterAll
    - Monitor::endpoint_restartlimits
    - Monitor::endpoint_resetstats
    - Monitor::get_status
    - Monitor::event_action
- plugin/Module.cpp:
    - MODULE_NAME_DECLARATION
- plugin/Module.h:
    - MODULE_NAME
- plugin/Monitor.conf.in:
    - generated plugin configuration
- plugin/CMakeLists.txt:
    - build options and targets

### Orphaned Code Notes
The coverage tool's method extractor also reports three identifiers in `plugin/Monitor.h` that are local variables rather than methods. They are listed above and attributed to the requirements they implement:
- `status` - local `uint32_t` result bitmask in `MonitorObject::Evaluate` (NOT_OPERATIONAL / EXCEEDED_MEMORY); see "Periodic evaluation".
- `guard` - local `Core::SafeSyncType<Core::CriticalSection>` lock in `MonitorObject::Measurement`, `Reset` and `BeginLifecycleUpdate`; see "Statistics collection" and "Observable activation tracking".
- `message` - local notification JSON string built in `MonitorObjects::Dispatch` and `Deinitialized`; see "Enforcement action" and "Automatic restart with windowed limit".

---

## Open Queries
- Should the restart counter doubling (see Known Gaps) be fixed, and which behavior is intended for `limit`?
- Should unknown callsigns return an error (HTTP 404 / JSON-RPC error) instead of success?
- Should ARCHITECTURE.md / PRODUCT.md be corrected to match the implementation?
- Should the `action` spelling `StoppedRestaring` be corrected to `StoppedRestarting` to match `MonitorPlugin.md` (a client-visible change)?

## References
- ARCHITECTURE.md, PRODUCT.md, plugin/CHANGELOG.md
- MonitorPlugin.md (Thunder-generated API documentation, used for the JSON-RPC reference)
- .github/instructions/*.instructions.md (plugin coding guidelines)

## Change History
- 2026-12-22 - openspec-explore - Initial spec generated from plugin/ source.
- 2026-12-22 - openspec-templater - Restructured to match spec template.
- 2026-12-22 - openspec-coverage - Added API reference from MonitorPlugin.md, component-to-code mapping, security requirements, and orphaned-code notes.
