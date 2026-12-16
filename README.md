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

## Hardware project: new battery and a printed shell
This is a workshop project, not a coding one. An adult handles the lithium cells and the cutting.

**Why** Our BB-8 charges to full (8.2 V) and then drops below 7 V within about a minute, so it stops moving and switches off. The cells are worn out. The game shows the voltage beside "connected", and the robot log records how many minutes it lasted, so you can measure before and after.

**The battery**
- Two lithium-polymer pouch cells, 3.7 V and about 350 mAh each, joined as one pack with a single connector.
- The original cells are reported as size 702035 (7 x 20 x 35 mm). Repairers of the similar Sphero 2.0 found that size a tight fit and suggest 702030 (30 mm long). Measure the old cells and the slot before ordering.
- Buy two cells with a protection circuit and wire leads. Search for "702030 3.7V 350mAh LiPo".
- The new cells are soldered onto the old lead. Cut one wire at a time so the two never touch. Never bend, squeeze or puncture a cell.
- Old cells are often swollen. Take them to a battery recycling drop-off, not the bin.

**Opening the ball** The shell is glued at the seam. Draw a marker line across the seam first so the halves line up again. Either tap all the way around the seam with a padded hammer until the glue cracks (slow, cleanest), or cut along the seam with a thin saw. Guides: the [iFixit BB-8 teardown](https://www.ifixit.com/Teardown/Sphero+BB-8+Teardown/148671) and "Sphero BB-8 Battery Replacement" on YouTube.

**The shell** Best is to glue the original halves back together. If they don't survive, print a new one. The inner robot drives on the inside of the ball, so the print has to get four things right:
- Smooth inside. Print each half like a bowl, open side up, with thin layers (0.08 mm), then sand the inside and coat it with a thin layer of epoxy or filler primer.
- Round and balanced, or it wobbles and drifts.
- Same wall thickness as the original. BB-8 charges through the shell and its head is held on by a magnet through the shell.
- Same inner diameter. The top wheels press on the ceiling of the ball. Measure the original with calipers once it is open (the ball is about 73 mm outside).

PETG or ABS/ASA is tougher than PLA for this. A stretch goal: design the halves to twist or snap together so the next battery swap needs no cutting. Nobody has published a tested BB-8 shell that we know of, so write down what you learn.

**Done looks like** BB-8 holds above 7.5 V for most of a play session, drives straight, still charges on its cradle, and keeps its head on.

## Contributing
Issues and pull requests are welcome: new missions, games, or support for more robots.

---
Fan-made and not affiliated with or endorsed by Sphero, Disney or Lucasfilm. BB-8 and other names belong to their owners and are used only to say which devices the game works with.

Licensed under the MIT License.
