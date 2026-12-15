# Robot Command Academy

A free browser game that teaches kids to code by driving a real rolling robot. Build programs from cards, play motion games with a wrist band, talk to the robot, or use an iPad as a remote.

**Play:** https://danielmich.github.io/robot-command-academy/

## What works with it
- **Sphero BB-8** (app-enabled droid), over Bluetooth
- **Force Band** for the band games (optional; there is an on-screen practice band)
- Everything also runs on screen with no robot connected

Other Sphero robots that use the same Bluetooth protocol may work. If you try one, open an issue and say how it went.

## Browsers
- **Chrome or Edge** on a Mac, Windows or Chromebook, or **Chrome on Android**: full Bluetooth.
- **iPad / iPhone:** Safari can't use Bluetooth. Use the iPad as a remote for a laptop (📱 Use an iPad, then scan the QR code), or open the game in the free **Bluefy** app.

## Run it yourself
It's one file. Download `index.html` and open it in Chrome.

## Camera arena

Lean a tablet or phone so its camera can see the floor, then open **Camera arena**.

1. Turn on the camera and drag the four dots to the corners of the play space. The picture zooms into that space.
2. The robot's light blinks pink so the camera can find it, and it rolls a short way so the game learns which way is which.
3. Pick a game: knock down the bad guys, slalom gates, or bowling. Tap in the picture to place things, then drag in the picture to drive.

The camera can be on the remote tablet (it drives through the laptop) or on the laptop itself. With no robot connected, a practice robot is drawn on screen so every game still works. The picture never leaves the device.

## Working on this

There is no build step. The whole game is `index.html`: the page, the styles and the code in one file.

**Run it**
1. Get the code: fork the repo on GitHub, then `git clone` your fork.
2. In the folder, run `python3 -m http.server 8000` and open `http://localhost:8000` in Chrome. (Opening the file directly also works, but the camera and Bluetooth need `localhost` or `https`.)
3. Change `index.html`, save, reload the page.

You don't need a robot. Every game has an on-screen practice robot, and the camera arena works with any webcam.

**Where things are in `index.html`** (search for these comment headings)
- `Real BB-8 over Web Bluetooth`: the `Droid` class. Every command sent to the robot goes through here (`roll`, `drive`, `brake`, `setColor`).
- `Missions` and `Running programs`: the card-coding missions.
- `band game framework`: the Force Band games (`BAND_GAMES`).
- `direct commands`: the talk buttons, voice commands and the dances (`act`).
- `Wire up: band, voice, remote`: the tablet remote. The laptop is the "host", the tablet is the "remote", and they pass small messages like `{t:'drive', s:50, h:90}`.
- `Camera arena`: corner setup, finding the robot by its light (`camFind`, `camTrack`), and the three camera games (`camGameTick`, `camDraw`).

Open Chrome's DevTools console to see errors. The robot log on the page shows what was sent to the robot.

**Send a change back**
Commit on a branch in your fork and open a pull request. Say what you tested and whether it was on screen or on a real robot.

**Ideas, easiest first**
- Play the camera arena with a real robot and write down what breaks. Nothing in it has been tested on a real robot yet.
- Tune the tracking. The camera follows the robot's pink light (`camTrack`). Does it work in normal room light? Would another colour, or following movement, work better?
- Tune the dance moves and the bowling roll distances on a real floor.
- New camera games: tap a spot and the robot drives there by itself, a maze with walls it must not cross, two players taking turns.
- Steer in the camera arena with the Force Band instead of dragging on the screen.
- Support another Sphero robot.

## Contributing
Issues and pull requests are welcome: new missions, games, or support for more robots.

---
Fan-made and not affiliated with or endorsed by Sphero, Disney or Lucasfilm. BB-8 and other names belong to their owners and are used only to say which devices the game works with.

Licensed under the MIT License.
