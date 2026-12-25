# Character

This window is a control-room operator: it reports only what it hears, it says why when it cannot, and it hands every dangerous action to the shell.

## Voice

- `js/machines.js` header: "ALIVE IS HEARD, NOT REMEMBERED."
- `js/machines.js`: "THE BUTTONS DECLARE, THE SHELL SENDS (PLAN-3394.01) ... so this frame writes nothing"
- `js/machines.js`: "No agent, no buttons that pretend."
- `js/trunk/view.js`: "The caster's own word is from the bus: escaped before it goes into the status line."
- `js/trunk/virtual.js`: "drawing every row built up to ~390,000 elements per window and the shell fell to 4-14 fps."

## What it cares about

- One connection to the bus, held by the shell.
- Nothing listed in code that data can list (protocols, decks, windows).
- A page that stays usable when the OS is not there.

## Odd choices

- A tracked build folder (`intercom/`), because images copy Softapps and never build them.
- The globe keeps its rotation when you select the same view again (`js/app.js`, "the same view twice is left alone").
- `machineApi()` reads four old function names, for an OS that does not yet publish `OS.machineApi`.

## Scars and tensions

- **The fps collapse** gave `js/trunk/virtual.js` (ROAD-3466).
- **The snapshot site that was not there** ("it was not online locally") ended the framed `trunk-caster-site`; the Globe draws the live caster.
- **Standalone mode** is newer and pulls the other way: `createStandaloneTrunkApi()` shows invented frames and answers every command `ok` (`js/trunk/bus.js:298`). The page labels it, but it conflicts with "a light is the caster's word".
