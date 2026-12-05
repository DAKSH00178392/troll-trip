<p align="center"><img src="logo.png" width="140" alt="Troll Trip logo"></p>

<h1 align="center">Troll Trip 😈</h1>

<p align="center">
  <b>A party platformer for 1–4 players where the levels lie to you and your friends do too.</b><br>
  Free in your browser on PC and phone. No download, no account.
</p>

<p align="center">
  <a href="https://daksh00178392.github.io/troll-trip/"><b>▶ Play now</b></a>
</p>

<p align="center"><i>Version 0.1 beta</i></p>

---

<p>
  <img src="media/trolled.jpg" width="49%" alt="A player presses the troll button and flips everyone's controls">
  <img src="media/lava.jpg" width="49%" alt="Four players climb away from rising lava">
</p>

## What is Troll Trip?

Everyone plays on one shared screen. The camera keeps all players in view, so there is no split screen. Each level is a short race, a coin grab, an escape or a team puzzle, and every level has tricks: floors that fall away, spikes that appear from nowhere, exits that run off, and signs that lie.

You can also troll each other. Grab a friend and throw them, stomp on their head, shove them into a trap, or press the **troll button** once per level to set off nearby traps or flip everyone else's controls. Each troll that knocks someone out earns you points.

## Ways to play

| Mode | Players | How it works |
|---|---|---|
| **Play on this screen** | 1–4 on one PC | Keyboard, game controllers, and up to 4 phones as controllers. The PC shows a QR code: scan it and your phone becomes a gamepad. |
| **Play online** | 2–4 | Everyone on their own phone or PC. Quick match, a list of public rooms, or a private room with a 4-letter code. |
| **On your phone** | 1 | Hold the phone sideways. A stick and buttons appear on the screen. |

## Install it like an app

Troll Trip can be installed from the browser, so it gets its own icon and opens full screen.

- **Chrome on PC:** open the game, then click the install icon at the right of the address bar (or ⋮ menu → **Cast, save and share** → **Install page as app**).
- **Chrome on Android:** ⋮ menu → **Add to home screen** → **Install**.
- **Safari on iPhone / iPad:** Share → **Add to Home Screen**.

After the first visit, playing with keyboard and game controllers also works offline. Phones as controllers and online play need the internet.

## The 10 levels

| # | Level | Type |
|---|---|---|
| 1 | Welcome! | Reach the exit first |
| 2 | Trust Me | Reach the exit first |
| 3 | Coin Rush | Grab the most coins (some are bombs) |
| 4 | Run For It | Keep up with the screen or you are out |
| 5 | Upside Down | Reach the exit, with gravity flips |
| 6 | Floor Is Lava | Climb and survive the rising lava |
| 7 | All Aboard | Team: the exit only opens when everyone is inside |
| 8 | Mirror Mind | Reach the exit, with swapped controls |
| 9 | Bomb Market | Grab the most coins (many bombs) |
| 10 | Final Troll | Keep up with the screen, faster |

A **party** game is level 1 plus 4 random levels. You can also play all 10 or practise one level.

## Controls

| Action | Keyboard | Controller | Phone |
|---|---|---|---|
| Move | A / D or ← / → | Left stick or d-pad | Stick |
| Jump (hold to jump higher) | W, ↑ or Space | A | JUMP |
| Grab / throw | J or E | B or X | GRAB |
| Troll button (once per level) | K or Q | Y | TROLL |
| Emotes | 1 – 4 | D-pad up | Emoji buttons |
| Pause | Esc or P | Start | II |

## Points

- Racing levels: 5 / 3 / 2 / 1 points for 1st to 4th (with 4 players). In "reach the exit" levels, you only score if you get there.
- Coin levels: ranked by coins.
- Team level: 3 points each when everyone gets in, plus 1 for the first one in.
- Troll points: knock someone out with a throw, a shove, a stomp or the troll button and you get a bonus point.

## How online play works

Players connect to each other directly (WebRTC through PeerJS) when their networks allow it. When they can't, the game falls back to a relay over secure WebSockets (MQTT). The host's game runs the level and sends it to everyone else, so all players see the same thing.

## Built with

- The HTML canvas for 2D graphics
- [PeerJS](https://peerjs.com/) for direct online connections (WebRTC)
- [MQTT.js](https://github.com/mqttjs/MQTT.js) for the relay fallback, using public HiveMQ and EMQX brokers
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) for the phone QR code
- The Web Audio API for synthesized sounds

## Feedback

Troll Trip is in **beta**. If you find a bug or have an idea, please [open an issue](https://github.com/DAKSH00178392/troll-trip/issues).
