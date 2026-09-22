# Running Locally

The hosted version at https://1j6c.github.io/jurassic-park-control-room/ is the same code. Run it locally if you want kiosk mode (no browser chrome at all), or if you're changing things.

## macOS and Linux

```bash
git clone https://github.com/1j6c/jurassic-park-control-room.git
cd jurassic-park-control-room
./start.sh
```

The script starts a local server on port 8765 and opens the first Chromium-based browser it finds (Chrome, Chromium, Brave, Edge) in kiosk mode, with its own temporary profile so your real browser isn't touched and the kiosk flags actually apply. Quit the browser (Cmd+Q or Ctrl+Q) and the server stops.

If it finds no such browser, it opens your default browser and waits for Enter to stop the server. Use Toolchest → System → Full screen.

Set `PORT=9000 ./start.sh` to use another port.

## Windows

Double-click `start.bat`. Same thing: local server, Chrome or Edge in kiosk mode. Needs Python 3 from python.org (tick "Add to PATH" in the installer).

## Any other way

It's static files. Anything that serves a folder over HTTP works:

```bash
python3 -m http.server 8765
npx serve .
php -S localhost:8765
```

Opening `index.html` straight from the disk (`file://`) works in Chrome for most things, but the microphone and a few APIs are happier over HTTP.

## Kiosk caveats

Kiosk mode hides the address bar and tabs. It does not block Cmd+Q, Alt+F4 or Cmd+Tab. Turning this into a real lockout of a machine needs a native app; that's not what this is.
