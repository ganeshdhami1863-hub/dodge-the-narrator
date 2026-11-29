<div align="center">

<img src="assets/banner.png" alt="Dodge the Narrator banner" width="100%">

<h1>Dodge the Narrator</h1>

<p><b>A tiny block wakes up, learns it was created to be deleted, and fights back.</b></p>

<p>A story-driven browser arcade game with 12 levels, a talking narrator, abilities that unlock as you go, and a cinematic ending. Pure HTML5 Canvas and JavaScript. No installs, no libraries, no build step.</p>

<p>
<a href="https://YOUR_USERNAME.github.io/dodge-the-narrator/"><img src="https://img.shields.io/badge/PLAY-ONLINE-22e4ff?style=for-the-badge" alt="Play online"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-ff3d81?style=for-the-badge" alt="MIT license"></a>
</p>

<p>
<img src="https://img.shields.io/badge/HTML5-Canvas-e34f26?logo=html5&amp;logoColor=white" alt="HTML5 Canvas">
<img src="https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&amp;logoColor=black" alt="Vanilla JavaScript">
<img src="https://img.shields.io/badge/dependencies-none-8b6bff" alt="No dependencies">
<img src="https://img.shields.io/badge/platform-desktop%20%7C%20mobile-22e4ff" alt="Desktop and mobile">
<img src="https://img.shields.io/badge/audio-Web%20Audio%20API-ff3d81" alt="Web Audio API">
</p>

<p>
<a href="#play-the-game">Play</a> |
<a href="#the-story">Story</a> |
<a href="#controls">Controls</a> |
<a href="#the-12-levels">Levels</a> |
<a href="#run-it-locally">Run locally</a> |
<a href="#add-your-own-level">Modding</a> |
<a href="#faq-and-troubleshooting">FAQ</a> |
<a href="#community">Community</a>
</p>

</div>

---

## Table of contents

- [About](#about)
- [Quick facts](#quick-facts)
- [Features](#features)
- [Play the game](#play-the-game)
- [The story](#the-story)
- [Controls](#controls)
- [Abilities](#abilities)
- [The 12 levels](#the-12-levels)
- [Scoring and difficulty](#scoring-and-difficulty)
- [A look inside the game](#a-look-inside-the-game)
- [Run it locally](#run-it-locally)
- [Deploy with GitHub Pages](#deploy-with-github-pages)
- [How it works](#how-it-works)
- [Add your own level](#add-your-own-level)
- [Project structure](#project-structure)
- [FAQ and troubleshooting](#faq-and-troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Community](#community)
- [Credits](#credits)
- [AI assistance disclosure](#ai-assistance-disclosure)
- [License](#license)

## About

**Dodge the Narrator** is a fast browser arcade game with a story. You play a small glowing block dodging hazards in an arena while a smug narrator comments on every move.

Halfway through, the block realizes it has been *created*. It learns to shield itself, dashes through danger, steals the narrator's code, and finally fights back to take control of the story.

> *"There. Created. Don't thank me. Just stay in the box."*
> The narrator, shortly before everything goes wrong for it.

The whole game lives in a single `index.html` file. Even the music and sound effects are generated live in your browser.

## Quick facts

| | |
|---|---|
| **Genre** | Story-driven arcade survival |
| **Levels** | 12 rounds plus a finale |
| **Playtime** | About 5 to 10 minutes for a full run |
| **Platform** | Any modern browser, desktop and mobile |
| **Tech** | HTML5 Canvas, vanilla JavaScript, Web Audio API |
| **Size** | One file, roughly 43 KB |
| **Dependencies** | None |
| **License** | MIT |

## Features

- **A story with a real arc:** the block is created, wakes up, survives, rebels, and wins.
- **12 levels plus a finale,** each with its own rule, color theme and narrator line.
- **A narrator that talks back:** 50+ lines that react to deaths, near misses, idling and even switching tabs.
- **Abilities that unlock with the story:** shield, dash, code fragments and a final reflect.
- **Unlock cards with looping demo clips** that show how each new ability works the moment you earn it.
- **Three kinds of danger:** orbs, homing shots and purple mines with warning circles.
- **Level rules that change how you play:** inverted controls, darkness, screen wrap, slippery ice, closing walls and hazards from below.
- **Combo scoring** with perfect blocks and near misses.
- **Procedural music** that speeds up each round, plus a full set of sound effects.
- **Glowing visuals:** particles, screen shake, slow-motion moments and a cinematic ending.
- **A clean main menu** with difficulty selector, level select, saved progress and best score.
- **Works on desktop and mobile,** with touch controls.

## Play the game

**Online:** [https://YOUR_USERNAME.github.io/dodge-the-narrator/](https://YOUR_USERNAME.github.io/dodge-the-narrator/)

> Replace `YOUR_USERNAME` with your GitHub username after turning on GitHub Pages. See [Deploy with GitHub Pages](#deploy-with-github-pages).

**In 10 seconds:**

1. Open the link.
2. Click the game once, so your browser allows sound.
3. Press `Enter` or click **Play**.
4. Move with `WASD` or the arrow keys. Do not get hit.

## The story

<details open>
<summary><b>The six acts</b> (no ending spoilers)</summary>

<br>

| Act | Rounds | What happens |
|---|---|---|
| **Created** | 1 | The block assembles from loose pixels. The narrator treats it as a test. |
| **Awareness** | 2 | The block pauses, sees the text box, and realizes someone made it. |
| **Survival** | 3-5 | The narrator tries to clean up its mistake. The block learns to protect itself. |
| **Rebellion** | 6-7 | The narrator panics. The block steals fragments of its code. |
| **Mayhem** | 8-11 | Ice, closing walls, flipped hazards, then everything at once. |
| **Out of Bounds** | 12 | The block fights back and reflects the final attacks at the narrator. |

The ending is a surprise. Beat the finale to see it.

</details>

![The story in six acts](assets/story.png)

<sub>Illustration of the story structure.</sub>

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | `WASD` or Arrow keys | Drag on the game |
| Shield (from round 3) | `Space` | Shield button |
| Dash (from round 5) | `Shift` | Dash button |
| Restart the current round | `R` | n/a |
| Pause | `P` | n/a |
| Mute | `M` | Sound button in the menu |
| Start / play again | `Enter` | Tap |
| Continue past an unlock card | `Enter` or `Space` | Tap |
| Back to the main menu (after the ending) | `Esc` | n/a |

## Abilities

Each time you unlock one, a card with a short looping demo appears. Press `Enter` or tap to continue.

| Ability | Unlocks | What it does |
|---|---|---|
| **Move** | Round 1 | Steer the block around the arena. |
| **Shield** | Round 3 | Blocks one hit, then recharges (3 seconds). Block right as a hazard arrives for a **perfect block**, with slow-motion and bonus points. |
| **Dash** | Round 5 | A quick burst during which nothing can hit you (1.3 second recharge). |
| **Code fragments** | Round 6 | Glowing code lines in risky spots. Collect them to slow the narrator's attacks in the finale. |
| **Reflect** | Round 12 | Your shield bounces the narrator's attacks back at it. Three hits end the fight. |

## The 12 levels

Every round lasts about 20 seconds, except the finale, which lasts until you win.

<details open>
<summary><b>Level list</b></summary>

<br>

| # | Name | Twist |
|---|---|---|
| 1 | Created | Learn to move and dodge |
| 2 | Awareness | The block wakes up (slow-motion moment) |
| 3 | Survival | Shield unlocked, **mines** appear |
| 4 | Survival | **Inverted controls** |
| 5 | Survival | **Darkness** with a small light circle, dash unlocked |
| 6 | Rebellion | **Homing shots**, code fragments |
| 7 | Rebellion | **Screen wrap**, more fragments |
| 8 | Slippery | **Ice floor**: you slide, so plan ahead |
| 9 | Squeeze | **Walls close in** as the round goes on |
| 10 | Flipped | Hazards also come **from below** |
| 11 | Chaos | Ice, closing walls and flipped hazards together |
| 12 | Out of Bounds | The finale: reflect the narrator's attacks |

</details>

Each round also has its own arena color, so you can tell levels apart at a glance.

## Scoring and difficulty

- **Score** comes from time survived, near misses, perfect blocks and fragments.
- A **combo multiplier** (up to x2.0) builds as you chain near misses, perfect blocks and pickups. Dying resets it.
- Choose **Easy, Normal or Hard** from the main menu:

| Difficulty | Hazard speed and spawn rate |
|---|---|
| Easy | x0.8 |
| Normal | x1.0 |
| Hard | x1.3 |

- Your **best score**, **furthest round** and **which unlock cards you have seen** are saved in your browser (`localStorage`). The level select unlocks as you progress, and starting from a later level shows the unlock cards you skipped.

## A look inside the game

<details>
<summary><b>The game screen, annotated</b></summary>

<br>

![Annotated game screen](assets/gameplay.png)

<sub>Illustration of the game screen: narrator box, round and score, shield and dash bars, code fragments, and a mine.</sub>

</details>

<details>
<summary><b>Key animation moments</b></summary>

<br>

![Animation storyboard](assets/animations.png)

<sub>Storyboard of key moments: assembling, awakening, shield, mine blast, reflect and the ending.</sub>

</details>

<details>
<summary><b>Things to look for</b> (small spoilers)</summary>

<br>

- The narrator reacts if you stand still, switch tabs, or nearly die.
- The browser tab title changes at different moments.
- The pink eye in the main menu follows your cursor.
- The **Quit** button under the game does not like being clicked.
- Something unexpected happens around the middle of the run.

</details>

## Run it locally

No build tools needed.

```bash
git clone https://github.com/YOUR_USERNAME/dodge-the-narrator.git
cd dodge-the-narrator
```

Then either **double-click `index.html`**, or serve it locally:

```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000
```

Any static file server works (`npx serve`, VS Code Live Server, and so on).

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute your game is live at `https://YOUR_USERNAME.github.io/dodge-the-narrator/`.

Also works on Netlify, Vercel and Cloudflare Pages: just point them at the repo with no build command.

## How it works

The game is one HTML file with no dependencies.

| Part | How |
|---|---|
| **Rendering** | One `<canvas>` (800 x 560) redrawn every frame with `requestAnimationFrame`. Glows use radial gradients and additive blending. |
| **Game loop** | `update(rd, dt)` and `draw()`. `rd` is real time and `dt` is scaled time, which is how slow-motion works. |
| **Game states** | `title`, `play`, `unlock`, `dead`, `crash`, `shatter` and `end`. |
| **Levels** | A plain array of objects (`RS`). Each object is one round's rules. |
| **Narrator** | Lines are stored in arrays and typed out letter by letter. Events like deaths and near misses pick lines from them. |
| **Audio** | The Web Audio API. A small sequencer plays a bass line, arpeggio and drums that speed up each round. Effects use oscillators and filtered noise. |
| **Menu** | Regular HTML and CSS layered over the canvas. |
| **Saved data** | `localStorage` keys: `dtn` (best score), `dtnR` (furthest round), `dtnU` (unlock cards seen). |

## Add your own level

Levels are entries in the `RS` array inside `index.html`. Add an object before the finale entry (the one with `fin:1`, which must stay last):

```js
{l:'I moved your walls. You are welcome.', r:.55, sh:1, sw:1, hm:1, ice:1, shrink:1, tip:'Optional hint shown for a few seconds'},
```

Then add a matching name to the `AN` array (the round title banner) in the same position.

| Flag | Meaning |
|---|---|
| `l` | The narrator's line when the round starts |
| `r` | Seconds between hazard spawns (smaller is harder) |
| `sh` | Shield available |
| `sw` | Mines enabled |
| `hm` | Homing shots enabled |
| `fg` | Code fragments spawn |
| `inv` | Inverted controls |
| `dark` | Darkness with a small light circle |
| `wrap` | The player wraps around the screen edges |
| `ice` | Slippery floor |
| `shrink` | Walls close in over the round |
| `rise` | Hazards also come up from below |
| `aw` | Plays the slow-motion awakening moment |
| `tip` | Hint text shown at the bottom |
| `fin` | Marks the finale (keep it on the last entry only) |

To add an **unlock card**, add an entry to the `UNL` object keyed by the round's zero-based index. Use `t` of `'sh'`, `'da'`, `'fr'` or `'rf'` to pick the demo animation.

## Project structure

```
dodge-the-narrator/
├── index.html          # the entire game (HTML, CSS and JavaScript)
├── assets/
│   ├── banner.png      # README banner
│   ├── banner.svg      # vector version of the banner
│   ├── story.png       # story illustration
│   ├── gameplay.png    # annotated game screen
│   └── animations.png  # animation storyboard
├── .github/
│   └── ISSUE_TEMPLATE/ # bug report and feature request templates
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE             # MIT
├── .gitignore
└── README.md
```

## FAQ and troubleshooting

<details>
<summary><b>I cannot hear any sound</b></summary>

<br>

- Click or press a key once inside the game. Browsers block audio until you interact.
- Check that the menu says **Sound: on** and that you have not pressed `M`.
- Raise your device volume. On an iPhone, turn off silent mode.

</details>

<details>
<summary><b>The game will not start or the screen is blank</b></summary>

<br>

The game uses a canvas feature (`roundRect`) that needs a reasonably recent browser: Chrome or Edge 99+, Firefox 112+, or Safari 16+. Update your browser and try again.

</details>

<details>
<summary><b>The game feels slow</b></summary>

<br>

Close other heavy tabs, and try a desktop browser. The glow effects are the most demanding part. Making the browser window smaller also helps.

</details>

<details>
<summary><b>The menu looks cut off on my phone</b></summary>

<br>

Rotate the phone to landscape, or scroll the menu. The menu is designed to fit a desktop-sized game window first.

</details>

<details>
<summary><b>How do I reset my progress?</b></summary>

<br>

Clear this site's data in your browser settings, or run this in the browser console:

```js
localStorage.removeItem('dtn'); localStorage.removeItem('dtnR'); localStorage.removeItem('dtnU');
```

</details>

<details>
<summary><b>The README images do not show on GitHub</b></summary>

<br>

Make sure the whole `assets/` folder was uploaded next to `README.md`. The images load by relative path.

</details>

## Roadmap

- [x] 12 levels and a finale
- [x] Shield, dash, fragments and reflect
- [x] Unlock cards with demo clips
- [x] Procedural music and sound effects
- [x] Main menu with level select and difficulty
- [ ] Level editor and custom levels
- [ ] Online leaderboard
- [ ] Gamepad support
- [ ] On-screen joystick for mobile
- [ ] More narrator lines and alternate endings
- [ ] Accessibility options (reduced flashing, larger text)

## Contributing

Pull requests and ideas are welcome.

1. Fork the repo and create a branch.
2. Make your change in `index.html` (no build step, just refresh the browser).
3. Test on desktop, and on mobile if you touched controls.
4. Open a pull request that explains what you changed and why.

See [CONTRIBUTING.md](CONTRIBUTING.md) for details, and use the issue templates to report bugs or suggest features.

## Community

- **YouTube:** [@fury-studio-india](https://youtube.com/@fury-studio-india?si=xa7r4mlXZcv-LVa9)
- **Discord:** [Join the server](https://discord.gg/2RAsaaKccF)
- **Instagram:** [@fury_studios_india](https://www.instagram.com/fury_studios_india?hvrq=YnVsdXlwd3RsdDZv)
- **LinkedIn:** [Ganesh Dhami](https://www.linkedin.com/in/ganesh-dhami-b846263a5?utm_source=share_via&utm_content=profile&utm_medium=member_android)

If you enjoy the game, a star on the repo helps a lot.

## Credits

Created by **Ganesh Dhami** (team *wind breaker*).

Thanks to everyone who plays and shares feedback.

## AI assistance disclosure

This game's code, visuals, music and sound effects, and documentation were created with **significant assistance from an AI assistant (Claude, by Anthropic)**.

No third-party images, fonts, audio files or libraries are used. All sounds and music are generated in the browser with the Web Audio API, and all graphics are drawn with code. The illustrations in `assets/` were generated from design files made for this project.

## License

Released under the [MIT License](LICENSE).

<div align="center">
<sub>Made for players who like talking back to narrators.</sub>
</div>
