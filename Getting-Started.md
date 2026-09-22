# Getting Started

## What you need

A desktop browser with a keyboard. Chrome gives the best result (good speech synthesis voices, smooth microphone recording). Firefox and Safari work. Sound on, or you miss half of it.

Phones get a polite refusal. It's a control room.

## The first minute

1. Open https://1j6c.github.io/jurassic-park-control-room/
2. The machine boots. It's an SGI running IRIX 4.0.5, so it takes its time. Press any key to skip.
3. You're logged in as `arnold`, Chief Engineer. The desktop shows the island map, the fence panel, the tour program, sensors, cameras, the weather, and a console at the bottom. Six more panels sit iconified along the bottom edge.
4. Click in the console and type `help`.

The clock top right runs on park time, three times faster than yours. The storm ETA and the boat's departure are next to it. Watch them.

## Things to try before it all goes wrong

```
status
who
cat /usr/nedry/todo.txt
ls -la /usr/nedry
keychecks
```

Drag windows around. Iconify one, click the icon at the bottom to bring it back. Double-click a title bar to maximize. Toggle map layers with the buttons under the map.

## What's about to happen

At 18:51 park time, roughly a minute after boot, Dennis Nedry's program runs. You'll see it on the map first: the fences go from yellow to red, one after the other. Then the cameras. Then the phones. Then the cars stop.

Type `access main program grid` and watch what happens. Do it three times. Then read [[Getting the Park Back]].

## Going faster

- `timescale 6` doubles the speed of park time. `timescale 12` if you're testing.
- `scenario skip` jumps to the next scheduled event.
- `timeline` shows what's scheduled and what already happened.
