# Architecture

No framework, no build step, no dependencies. Twelve scripts loaded in order with plain `<script>` tags, sharing one global, `JP`. Read them in this order and the whole thing makes sense in an afternoon.

| File | What it owns |
|---|---|
| `js/core.js` | `JP.bus` (events), `JP.state` (scenario state), `JP.sys` (the model of every park system), `JP.clock` (one requestAnimationFrame loop, park time, throttled subscribers), `JP.log`, `JP.store`, `JP.AUTHOR` |
| `js/audio.js` | Every sound, synthesized with Web Audio: room hum, rain, thunder, klaxon, footsteps, roar, clicks, beeps, the chime; the ring-modulated voice with an analyser for the jaw; speech synthesis fallback; microphone recording |
| `js/wm.js` | The window manager: open, focus, drag, resize, iconify, maximize, close, destroy |
| `js/fs.js` | The virtual file system as a tree of `D()` directories and `F()` files. Files can be functions, evaluated on read |
| `js/island.js` | The SVG map: coast, paddocks, fences, sensors, roads, buildings, animals (random walk with point-in-polygon), vehicles along paths (`getPointAtLength`), storm overlay. Ticks every frame |
| `js/panels.js` | Every panel as `def(id, {title, build})`. `build` returns `{update}`, called at a few hertz while the window is visible. Buttons carry `data-cmd` and type into the console |
| `js/shell.js` | The console: output, input, history, completion, the command table, the denial cadence, the back door |
| `js/fsn.js` | The 3D navigator: layout of the directory tree in 3D, a hand-rolled perspective projection, painter's algorithm, keyboard and mouse |
| `js/nedry.js` | The lockout: the stage (cartoon SVG or photo with a split jaw), the multiplying windows, the voice loop, the amplitude-to-jaw loop, the setup panel |
| `js/scenario.js` | The timeline (`EVENTS` at park-time offsets), the sabotage cascade, shutdown, the shed, reboot, recovery, the incident report, the storm simulation, the reminders |
| `js/boot.js` | Boot and reboot sequences |
| `js/main.js` | Wiring: Toolchest, clock bar, effects (flash, shake, ripple), the cup of water, initial layout |

## How things talk

`JP.bus.emit('log', ...)` is how the park speaks; the console listens. `JP.clock.onFrame(fn)` is the only animation loop. Panels don't listen to events, they re-render from `JP.sys` a few times a second, which keeps them dumb and hard to break.

Park time only advances while the tab is visible (requestAnimationFrame pauses in hidden tabs). That's deliberate.

## Adding a command

In `js/shell.js`, add a function to `cmds`. It receives `(args, fullLine)` and prints with `print(text, cls)` or `typeOut(text, cls, msPerChar)`. Add its name to `hiddenCmds` if it's an easter egg, so Tab completion doesn't reveal it. If it should be denied during the lockout, add it to `SYSTEM_CMDS`.

## Adding a panel

In `js/panels.js`, `def('myid', { title, glyph, build(body) { return { update() { body.innerHTML = ... } }; } })`, give it a rectangle in `rect()`, and open it from `main.js` or the Toolchest.

## Adding a scenario event

In `js/scenario.js`, push `{ at: parkSeconds, id, label, run() {} }` into `EVENTS`. `schedule(delay, fn)` runs something a few park seconds later.

## Sound

All of it is in `audio.js`. Most sounds are a `tone()` (oscillator with an envelope) or a `burst()` (filtered noise with an envelope), or both. The T-Rex footstep is a 40 Hz sine sliding to 28 Hz plus a low-passed noise thump, and it emits a `thump` event the desktop uses to shake.
