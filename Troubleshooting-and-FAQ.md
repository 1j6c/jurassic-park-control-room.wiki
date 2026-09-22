# Troubleshooting and FAQ

**No sound.** Browsers refuse to play audio until you've clicked or pressed a key. The boot skip counts. If the `♪` in the clock bar is struck through, it's muted: click it or type `unmute`.

**The voice is a robot but not my voice.** No recording yet, so it's speech synthesis. Toolchest → System → Nedry Setup → Record.

**The microphone button does nothing.** The browser blocked the microphone for this site, or you're on `file://`. Check the padlock icon in the address bar, or run it over HTTP (see [[Running Locally]]).

**The photo doesn't show.** Drag it onto the desktop, or use the file picker in Nedry Setup. It must be an image. Very large images are scaled down automatically.

**Time isn't moving.** The tab is hidden or the window is minimized. Park time only runs while the page is visible. Also check `scenario status`: it may be paused.

**Nothing happens when I type.** Click inside the console window first. If a Nedry window has focus, click the console.

**I'm locked out and stuck.** Read [[Getting the Park Back]]. Short version: `shutdown`, then `y`.

**I did `shutdown` before the sabotage.** Hammond won't let you. Wait for 18:51.

**The shed won't let me flip breakers.** Prime first (four pumps), then the main, then the others.

**`fences reset` says no main power.** You're not out of the shed yet, or the machine hasn't rebooted.

**The T-Rex breached even though I fixed the fences.** It can't, since v1.0.0. If you see it, open an issue with the log.

**It's slow.** Turn off the CRT filter (Toolchest → System). Close the camera window: it's the most expensive one. Chrome is faster than Firefox for the SVG map.

**It says "This is a control room, not a phone".** Correct.

**Does it send anything anywhere?** No. The page's Content Security Policy forbids any network connection. Your photo and voice stay in your browser's local storage.

**Can I use this for a party, a prank, a stream, a museum?** Yes, it's MIT. Kiosk mode is made for it. See [[Running Locally]].

**Is this affiliated with anyone?** No. See [[Provenance]] and the license.
