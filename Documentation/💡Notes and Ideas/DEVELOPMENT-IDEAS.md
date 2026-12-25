# Development ideas visible in the code

This page records ideas that the code and history show. Roadmap items are only in the APK.audio `roadmap.htm`.

| Idea | Where | Reason |
|---|---|---|
| The intercom trunk as a bus plugin | ROAD-3440, `js/trunk/bus.js` | Any app reads the same retained documents; no second HTTP server. |
| One window per panel and protocol, from data | ROAD-3453, `tools/build-trunk-windows.mjs` | A new protocol appears without a code change. |
| Windowed tables | ROAD-3466, `virtual.js` | A fast fader keeps thousands of rows. |
| Declared machine actions | PLAN-3394.01, `actionsFor()` | The agent says what it can do; the OS confirms. |
| One shared matrix for all windows | SharedWorker, footer strip | The same station follows you across the OS. |
| Standalone demonstration | `createStandaloneTrunkApi`, `createStandaloneMachineApi` | The page is never a dead screen. |
| Shared widgets vendored | `vendor/apk-table` (ROAD-3494), `apk-softapp` (ROAD-3695) | One table and one problem report across softapps. |
