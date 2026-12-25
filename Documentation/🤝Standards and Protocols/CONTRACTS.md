# Contracts

## The shell APIs this window reads (`window.parent.OS`)

| API | Version | Shape | Kept by |
|---|---|---|---|
| `OS.trunkApi` | `TRUNK_API = 1` | `snapshot()`, `watch(fn)`, `command(verb, args)`, `signedIn()` | `js/trunk/bus.js:16`, `:19` |
| `OS.machineApi` | `MACHINE_API = 1` | `list()`, `read(host)`, `watch(fn)`, `command(request)` | `js/machines.js:122`, `:132` |
| fallback machine functions | — | `machineBusList`, `machineBusRead`, `machineBusWatch`, `machineCommand` | `js/machines.js:123-148` |
| `OS.setIntercomStrip(on)`, `OS.intercomStripOn()` | — | footer keys switch | `js/app.js` `footerSwitch` |

## Bus contract (`contracts/TRUNK.md` at the APK.audio root)

This window never connects to the broker; the shell does. It reads `trunk/…` documents and `trunk_sim/…`, and its commands go to `trunk/outgoing/command`, answered on `trunk/incoming/result`. Machines come from `APK.audio/System/BareMetal/MonitorProbes/{probe}/{host}/` (`status` retained, `telemetry`, PLUGIN.MACHINE `incoming/detail` and `incoming/state`).

## Command verbs the views send

| Verb | Sent by |
|---|---|
| `connect`, `release` | simulator, deck |
| `rename` | racks |
| `book`, `cancel_booking` | usage |
| `relay_bind`, `relay_unbind`, `relay_event` | relay |
| `crosspoint_reset`, `taps_unity` | crosspoints |
| `fader_quick`, `fader_preset`, `clock` | simulator |
| `panel_seek` | users |
| capture verbs | analyzer |

Arguments and rules are the table in `contracts/TRUNK.md`.

## Machine command request

`{probe, host, verb, action, name, mac, dry_run}` (`js/machines.js`, `mountMachines`). Verbs: `power` (`on`, `cycle`, `off`), `run`, `deploy`. The reply is `{cancelled, log_id, command_id}`. `tests/contract.test.mjs` holds the values to the SDK's `machine_command` contract.

State words (from `contracts/tokens/state.json`): `online`, `offline`, `unresponsive`, `stale`, `unknown` (`js/machines.js:42`). Trust window `TRUST_MS` = 300 000 ms (`:32`). Table id `trunk-caster-machines` (`:281`).

## Routes (URL hash)

`#globe #relay #simulator #crosspoints #usage #space #racks #users #analyzer`, `#deck/<model>`, `#sim/<protocol>`, `#tc`, `#tc/<page>` (old names), `#matrix #panel #mc3 #emu`, `#machines` (`js/trunk/routes.js`, `js/app.js:26`). Intercom pages are framed as `intercom/<page>.html?engine=local` (`js/app.js:92`).

## Frame messages (footer strip)

`intercom/strip.html` and the OS footer use `STRIP_WIRE = 1` (see microcom-sim `src/strip/wire.ts`).

## Browser storage

| Key | Content | Kept by |
|---|---|---|
| `microcom.strip.station` | your station | `js/app.js:29` |
| `tc-deck-bind:<model>:<frame>:<target>` | a deck key's port | `js/trunk/views/deck.js:93` |

## Data files

- `data/decks/panel.schema.json` (JSON Schema 2020-12): `name, device{model, rows, cols}, matrix, port, buttons[]`; action `talk|listen|call|hangup|reply|page|none`; mode `momentary|latch`.
- A panel file can also carry `api`, `name_on_matrix`, `poll_ms`, `pages`, `encoders[]{index,label,action,target}`, and per button `colors{idle,active,incoming,text}`, `icon`, `hold_to_latch_ms` (`data/decks/panel.schema.json`). `device.model` is a closed list of eleven names. `data/decks/index.json` rows are `{model, name, rows, cols}`; `data/protocols.json` rows are `{id, name}`.
- `tools/build-trunk-windows.mjs` reads `PLUGIN.TRUNK_CASTER/SRC/data/protocols.json` and `data/seed/` (`:36`, `:71-113`), and writes `PODS/POD.THIN/OS/*/display.json`; it removes a window it wrote whose source is gone (`:172-181`).
- `data/decks/index.json`, `data/protocols.json`: written by `tools/build-trunk-windows.mjs` (`--check`).
- `data/land.json`: globe outline.

## Window descriptors

`display.json` (`id` `Intercom_TRUNK_CASTER`, group `Intercom`); `build-trunk-windows.mjs` writes one more per view, deck and protocol into `PODS/POD.THIN/OS/`. `APKSoftapp.describe` in `js/app.js` lists inputs, outputs, controls and problem codes `fetch_failed, http_not_found, bad_json, control_rejected, control_unconfirmed, device_unreachable`.

## Command line

`npm test`, `npm run build:intercom` (`tools/build-intercom.sh`), `npm run build:windows`. Node 22.18 or later.

## Command arguments as the views send them

| Verb | Arguments | Kept by |
|---|---|---|
| `connect` | `from, from_port, to, to_port, why` | `js/trunk/views/deck.js:161-168`, `views/simulator.js:61` |
| `release` | `connection` | `views/deck.js:155-181`, `views/simulator.js:23` |
| `rename` | `frame, port, name, l6, l8, l16` | `views/racks.js:21-24` |
| `book` | `frame, port, program, start_hour, minutes, kind (panel, input), to, daily` | `views/usage.js:37-41` |
| `cancel_booking` | `booking` | `views/usage.js:25` |
| `relay_bind` | `matrix, port, device_id, device_label, kind` | `views/relay.js:19-22` |
| `relay_unbind` | `matrix, port` | `views/relay.js:35` |
| `relay_event` | `kind, device_label, matrix, port, peak_dbfs, threshold_dbfs, note` | `views/relay.js:23-26` |
| `fader_quick` | `speed` or `running` | `views/simulator.js:35-48` |
| `clock` / `fader_preset` | `hour` / `preset` | `views/simulator.js:50-53` |
| `crosspoint_reset` | `{}`, after a confirm | `views/crosspoints.js:30` |
| `taps_unity` | `frame` | `views/crosspoints.js:50` |
| `panel_seek` | `from, panel_frame, panel_port, why` | `views/users.js:31-33` |
| `capture_start` / `capture_stop` | `note` / none | `views/analyzer.js:27-28` |

## The store (`OS.trunkApi.snapshot()`)

Members the views read: `caster{state,…}`, `sim{state,speed,hour,running}`, `frames`, `trunks`, `connections`, `crosspoints`, `bookings`, `sites`, `relay`, `events[]{kind, at, event}`, `sims`, `simWire{protocol:{frame:{acks,rejects,lastReject}}}`, and `views.{Status, Presets, Report, Bandwidth, Productions, PhoneBook, Taps, Captures, Capture}` (`js/trunk/bus.js:40-293`, `js/trunk/views/`). `trunkApi()` returns the shell API or `{missing}` (`js/trunk/bus.js:19-31`).

## Standalone mode (outside the OS shell)

`createStandaloneTrunkApi()` serves built-in sample data and answers every command `{status:'ok', ok:true}` with id `standalone.…`; nothing is sent (`js/trunk/bus.js:295-409`). If `window.APKBus` exists, it subscribes `trunk/#` as client `tc-standalone-<random>` and reads only `…/incoming/state` (`:310-327`). The machines tab does the same with sample machines and answers `{cancelled:false, log_id, command_id}` (`js/machines.js:165-272`).

## Machine record fields

`{host, segment, probe, heardAt, statusAt, status{status, reason, at}, telemetry{os{system,release,architecture,uptime_sec}, cpu{overall_percent,core_count,load_avg{1m},temperatures}, memory{percent,total_mb}, storage{partitions[{mountpoint,percent,total_gb}]}, network{interfaces}}, detail{hostname, power_method, commands[], deploys[], macs[{interface,mac}]}, answer{verb, action, name, status, dry_run, detail, at_ms}}` (`js/machines.js:42-105`, `:170-240`). A wake request is `power on` with the MAC from `detail` (`:82-86`).

## Additions: built intercom pages, window topics, build files

| Contract | Direction | Detail | Kept at |
|---|---|---|---|
| `GET /api/clip/{id}.wav[?k=token]` | HTTP read by the built intercom pages | a recorded talk segment from the engine, when the engine is not local | `SRC/microcom-sim/src/local/mode.ts:98`, built into `intercom/assets/` |
| `GET /api/state` | HTTP probe by the built pages | JSON or 403 means a remote engine (2.5 s limit) | `SRC/microcom-sim/src/local/mode.ts:35` |
| `APK.audio/Gui/Display/{id}` | written into each window descriptor | the `topic` of the OS window of that view, deck or protocol | `tools/build-trunk-windows.mjs:127` |
| `intercom/BUILT-FROM` | file | the `microcom-sim` commit that `intercom/` was built from | `tools/build-intercom.sh` |
| `.gitmodules` | — | `SRC/microcom`, `SRC/microcom-sim` | `.gitmodules` |
| Standalone machine data | — | outside the OS shell `#machines` shows built-in sample probes; they are not bus traffic | `js/machines.js:165` |

The other URL parameters, browser storage and engine messages of the intercom pages are in the contracts page of `SRC/microcom-sim`.

## Names in the source that are not contracts

The source holds these names. Each one is not a contract, for the reason given.

| Name | File and line | Why |
|---|---|---|
| `APK.audio/System/BareMetal/MonitorProbes/portal-audio-01` | `js/machines.js:174` | demo data: sample machine of `createStandaloneMachineApi()` for use outside the OS shell; instance of pattern `APK.audio/System/BareMetal/MonitorProbes/{probe}/{host}` |
| `APK.audio/System/BareMetal/MonitorProbes/trunk-caster-node` | `js/machines.js:197` | demo data: sample machine of `createStandaloneMachineApi()` for use outside the OS shell; instance of pattern `APK.audio/System/BareMetal/MonitorProbes/{probe}/{host}` |
| `APK.audio/System/BareMetal/MonitorProbes/ob-truck-gateway` | `js/machines.js:220` | demo data: sample machine of `createStandaloneMachineApi()` for use outside the OS shell; instance of pattern `APK.audio/System/BareMetal/MonitorProbes/{probe}/{host}` |

## Audit coverage

Read line by line: `js/app.js`, `js/trunk/bus.js`, `js/trunk/routes.js`, `js/trunk/views/crosspoints.js`, `views/space.js`, `tools/build-intercom.sh`, `display.json`, `package.json`, `.gitmodules`, `data/decks/panel.schema.json`, this page. Read in part: `js/machines.js` (to about line 285), `tools/build-trunk-windows.mjs` (to about line 136). Searched only: the other views (`deck`, `relay`, `users`, `usage`, `racks`, `analyzer`, `simulator`, `sim`, `globe`), `js/trunk/view.js`, `dom.js`, `virtual.js`, `index.html`. Samples only: `data/decks/streamdeck-plus.json`, `data/decks/index.json`, `data/protocols.json`. NOT read: `data/land.json`, the other deck files, `css/`, `tests/`, `README.md`, `vendor/`, `intercom/` (build output). The submodules `SRC/microcom` and `SRC/microcom-sim` have their own pages. The tests were not run.
