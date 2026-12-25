# Architecture — INTERCOM.TRUNK-CASTER

## Use

Open **Intercom** › **TRUNK-CASTER** (🌐) from the OS menu, or one of its tabs directly. Routing is by hash:

| Hash | Tab | Source |
|---|---|---|
| `#globe` (default) · `#relay` · `#simulator` · `#crosspoints` · `#usage` · `#space` · `#racks` · `#users` · `#analyzer` | the Trunk-Caster views | `js/trunk/views/<view>.js`, off the shell's trunk store |
| `#deck/<model>` | one Stream Deck panel | `js/trunk/views/deck.js` + `data/decks/<model>.json` |
| `#sim/<protocol>` | one protocol's frame simulator | `js/trunk/views/sim.js` |
| `#tc`, `#tc/<page>` | the old snapshot routes | land on the view that replaced the page (`js/trunk/routes.js`) |
| `#matrix` · `#panel` · `#mc3` · `#emu` | 🎛 Matrix · 🎙 Panels · 🗂 MicroCOM III · 💾 Emulator | `intercom/<page>.html?engine=local` |
| `#machines` | 🖥 Machines | `js/machines.js` |

The footer strip (`PODS/POD.THIN/OS/Footer/intercom-strip`) frames `intercom/strip.html`; the station chosen there is
shared through `localStorage` `microcom.strip.station`, which the Panels tab opens on. The header's
**🎙 keys in the footer** switch brings the strip back after it is taken off.

## How it works

```
index.html ─▶ js/app.js route()
   ├─ Trunk-Caster view ─▶ js/trunk/routes.js routeOf() → mountView(create) (js/trunk/view.js):
   │     trunkApi(window.parent.OS) → OS.trunkApi v1 { snapshot, watch, command, signedIn }
   │     the shell (APK:OS/Network/trunk-bus) keeps every retained trunk / trunk_sim document
   │       (contracts/TRUNK.md) and a ring of events; view.update(store) on every change (≤ 4/s)
   │     a command → OS.trunkApi.command(verb, args): parseTrunkCommand, `who` = the person signed in,
   │       publish trunk/outgoing/command, resolve on trunk/incoming/result (or "unanswered" after 15 s)
   ├─ intercom tab ─▶ iframe intercom/<matrix|panel|mc3|emu>.html?engine=local
   │     (microcom-sim's local engine in a SharedWorker; every window shares one matrix)
   └─ machines ─▶ mountMachines(): machineApi(window.parent.OS) → { list, read, watch, command }
         (OS.machineApi held to MACHINE_API = 1, or the four named machineBus*/machineCommand functions)
         APK.audio/System/BareMetal/MonitorProbes/{probe}/{host}/status (retained) + telemetry
         judge() → state.json words: online (heard ≤ TRUST_MS) · offline (said so, newer than the last sample) · unresponsive (quiet past TRUST_MS) · stale (remembered online, unheard) · unknown
         rows drawn with data-apk-state + vendor/apk-contracts/apk-tokens.css
         health(): fullest partition, hottest sensor, …
         actionsFor(detail): ⏻ ›_ ⤒ → command({probe, host, verb, action|name, mac, dry_run}) — the OS confirms,
         logs and publishes; answerLine() reads the retained incoming/state answer
```

## Standalone mode

`mountView()` (`js/trunk/view.js`) and `mountMachines()` (`js/machines.js`) use built-in sample stores when there is no shell (`createStandaloneTrunkApi`, `createStandaloneMachineApi`). Any `trunkApi()` failure, including a version mismatch, takes this path.

## Files

| Path | Role |
|---|---|
| `index.html`, `css/app.css` | The window: tab bar, Trunk-Caster pane, intercom frame, machines pane |
| `js/app.js` | Hash routing, `?engine=local`, the footer-keys switch |
| `js/trunk/` | The Trunk-Caster views: `bus.js` (the shell's trunkApi), `view.js`, `routes.js`, `dom.js`, `virtual.js` (windowed tables and lists: only the rows in sight are drawn, ROAD-3466), `views/*.js` |
| `data/` | Written by `tools/build-trunk-windows.mjs`: `protocols.json`, `decks/`, `land.json` |
| `tools/build-trunk-windows.mjs` | One APK:OS window per view, Stream Deck and protocol, from data; `--check` |
| `js/machines.js` | The Machines tab |
| `intercom/` | microcom-sim's static build (tracked); `BUILT-FROM` |
| `tools/build-intercom.sh` | Rebuilds `intercom/` from `SRC/microcom-sim` |
| `tests/` | `node --test` (`npm test`): `trunk`, `machines`, `contract` (machine_command vectors + TS twin from the root `contracts/`), `shell` (`machineApi` + the OS's machine-bus store) |
| `SRC/microcom-sim` | Submodule: the public simulator |
| `SRC/microcom` | Submodule: the private archive — never in an image |
