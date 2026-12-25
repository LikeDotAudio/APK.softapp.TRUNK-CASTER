# Manual: TRUNK-CASTER

This manual uses Simplified Technical English.

## Purpose

TRUNK-CASTER shows the intercom trunking system, the MicroCOM II intercom and the bare metal machines. It is one window of the APK.audio OS.

## Before you start

- Open the window from the APK.audio OS. The OS holds the message bus.
- Make sure that PLUGIN.TRUNK_CASTER and PLUGIN.TRUNK_SIM run for live trunk data.
- Make sure that a monitor probe runs on each machine that you want to see.

WARNING: Outside the OS shell, the window shows built-in sample data. It says "Standalone Bus". A command then changes only the sample. Do not use this mode to judge the real system.

## Open the window

1. Open the Intercom menu.
2. Select TRUNK-CASTER, or one of its tabs.
3. Look at the status line. It shows the caster state, the frame count and the connection count.

## Operate the trunk views

1. Select a tab: Globe, Relay, Simulator, Cross Points, Usage, Space, Racks, Users or Analyzer.
2. Fill the form of the action that you want.
3. Press the button.
4. Read the message at the bottom of the window.

| Task | Tab | Action |
|---|---|---|
| Connect two ports | Simulator | Fill the connect form, then press Connect. |
| Release a connection | Simulator | Press Release on its row. |
| Change the simulated speed | Simulator | Move the fader. |
| Book a port | Usage | Fill the booking form, then press Book. |
| Rename a port | Racks | Fill the form, then press Rename. |
| Bind a sound card to a matrix port | Relay | Fill the form, then press Bind. |
| Record the caster traffic | Analyzer | Start a capture. Stop it later. |

CAUTION: The trunk views send a command at once. Only "Reset every crosspoint" asks you to confirm.

## Use a Stream Deck panel on screen

1. Select a model in "Decks".
2. Select the frame.
3. Enter the port of this panel.
4. Click a key to latch it. Hold a momentary key.
5. Use "Bind keys" if a key does not find its port.

A key lights only when a live connection joins the two ports. The browser keeps your bindings.

## Operate the intercom

1. Select Matrix, Panels, MicroCOM III or Emulator.
2. Use the matrix as the [simulator manual](https://github.com/LikeDotAudio/microcom-sim/blob/main/Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) says.
3. Turn on "keys in the footer" to put your station keys in the OS taskbar.

## Operate the machines

1. Select Machines.
2. Read the state of each machine.
3. Press the power, command or deploy button of a machine.
4. Select one action from the list.
5. Confirm in the OS dialog.
6. Read the answer under the buttons.

WARNING: Power off and reboot act on a real machine. Select "rehearse (dry run)" first if you are not sure.

A machine is online only while its samples arrive. After five minutes of silence it is dead.

## Screens

The pictures show the window outside the OS shell, with the built-in sample data.

![Globe view with sites and trunks](../%F0%9F%93%B8Shots/globe.png)

![Cross Points view](../%F0%9F%93%B8Shots/crosspoints.png)

![Stream Deck XL panel](../%F0%9F%93%B8Shots/deck.png)

![Matrix from the intercom build](../%F0%9F%93%B8Shots/matrix.png)

![Key panel from the intercom build](../%F0%9F%93%B8Shots/panel.png)

![Key strip for the OS taskbar](../%F0%9F%93%B8Shots/strip.png)

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The window says "Standalone Bus" | The page is not inside the OS. | Open it from the Intercom menu. |
| "This OS keeps no Trunk-Caster store" | The OS images are old. | Rebuild WEB.Frontend-Assets and WEB.OsApi. |
| "This OS cannot show the machines" | The machine API versions are different. | Update the OS or this window. |
| The caster word is "unheard" | The caster sent no state. | Check PLUGIN.TRUNK_CASTER. |
| A machine row has no active buttons | No machine agent answered, or the machine is dead. | Start PLUGIN.MACHINE on the machine. |
| The Decks list is empty | `data/decks/index.json` is missing. | Run `npm run build:windows`. |
| A new intercom version does not show | `intercom/` is old. | Run `tools/build-intercom.sh`. |

## Limits

- On 2026-12-24, `npm test` had 37 passes and 1 failure. `intercom/` was built from microcom-sim 74fcd49, but the pinned commit is newer.
- The pinned microcom-sim pages load scripts by absolute URL. A rebuild of `intercom/` from it gives pages with no application code.
- The intercom pages run the matrix in your browser. They do not control a real intercom.
