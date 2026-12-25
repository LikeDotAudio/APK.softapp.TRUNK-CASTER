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
- `data/decks/index.json`, `data/protocols.json`: written by `tools/build-trunk-windows.mjs` (`--check`).
- `data/land.json`: globe outline.

## Window descriptors

`display.json` (`id` `Intercom_TRUNK_CASTER`, group `Intercom`); `build-trunk-windows.mjs` writes one more per view, deck and protocol into `PODS/POD.THIN/OS/`. `APKSoftapp.describe` in `js/app.js` lists inputs, outputs, controls and problem codes `fetch_failed, http_not_found, bad_json, control_rejected, control_unconfirmed, device_unreachable`.

## Command line

`npm test`, `npm run build:intercom` (`tools/build-intercom.sh`), `npm run build:windows`. Node 22.18 or later.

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
