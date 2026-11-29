<div align="center">

<img src="assets/banner.png" alt="Dodge the Narrator banner" width="100%">

<h1>Dodge the Narrator</h1>

<p><b>A tiny block wakes up, learns it was created to be deleted, and fights back.</b></p>

<p>A story-driven browser arcade game with 12 levels, a talking narrator, abilities that unlock as you go, and a cinematic ending.<br>Pure HTML5 Canvas and JavaScript. No installs, no libraries, no build step.</p>

<p>
<a href="https://ganeshdhami1863-hub.github.io/dodge-the-narrator/"><img src="https://img.shields.io/badge/%E2%96%B6%20PLAY%20NOW-22e4ff?style=for-the-badge" alt="Play now"></a>
<a href="https://github.com/ganeshdhami1863-hub/dodge-the-narrator/archive/refs/heads/main.zip"><img src="https://img.shields.io/badge/DOWNLOAD-ZIP-8b6bff?style=for-the-badge" alt="Download ZIP"></a>
<a href="https://github.com/ganeshdhami1863-hub/dodge-the-narrator/issues/new/choose"><img src="https://img.shields.io/badge/REPORT-A%20BUG-ff3d81?style=for-the-badge" alt="Report a bug"></a>
</p>

<p>
<a href="https://youtube.com/@fury-studio-india?si=xa7r4mlXZcv-LVa9"><img src="https://img.shields.io/badge/YouTube-Subscribe-ff0000?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="YouTube"></a>
<a href="https://discord.gg/2RAsaaKccF"><img src="https://img.shields.io/badge/Discord-Join-5865f2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Discord"></a>
<a href="https://www.instagram.com/fury_studios_india?hvrq=YnVsdXlwd3RsdDZv"><img src="https://img.shields.io/badge/Instagram-Follow-e4405f?style=for-the-badge&amp;logo=instagram&amp;logoColor=white" alt="Instagram"></a>
<a href="https://www.linkedin.com/in/ganesh-dhami-b846263a5?utm_source=share_via&amp;utm_content=profile&amp;utm_medium=member_android"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"></a>
</p>

<p>
<img src="https://img.shields.io/badge/HTML5-Canvas-e34f26?logo=html5&amp;logoColor=white" alt="HTML5 Canvas">
<img src="https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&amp;logoColor=black" alt="Vanilla JavaScript">
<img src="https://img.shields.io/badge/dependencies-none-8b6bff" alt="No dependencies">
<img src="https://img.shields.io/badge/audio-Web%20Audio%20API-ff3d81" alt="Web Audio API">
<img src="https://img.shields.io/badge/license-MIT-22e4ff" alt="MIT license">
</p>

</div>

> [!TIP]
> **Play in 10 seconds:** press **PLAY NOW**, click the game once so your browser allows sound, then press `Enter`. Move with `WASD` or the arrow keys, and do not get hit.

## Contents

| | | |
|---|---|---|
| [About](#about) | [Features](#features) | [The story](#the-story) |
| [Controls](#controls) | [Abilities](#abilities) | [The 12 levels](#the-12-levels) |
| [Scoring and difficulty](#scoring-and-difficulty) | [A look inside the game](#a-look-inside-the-game) | [Run it locally](#run-it-locally) |
| [Deploy with GitHub Pages](#deploy-with-github-pages) | [How it works](#how-it-works) | [Add your own level](#add-your-own-level) |
| [FAQ and troubleshooting](#faq-and-troubleshooting) | [Roadmap](#roadmap) | [Contributing](#contributing) |
| [Community](#community) | [AI assistance disclosure](#ai-assistance-disclosure) | [License](#license) |

## About

**Dodge the Narrator** is a fast browser arcade game with a story. You play a small glowing block dodging hazards in an arena while a smug narrator comments on every move.

Halfway through, the block realizes it has been *created*. It learns to shield itself, dashes through danger, steals the narrator's code, and finally fights back to take control of the story.

> *"There. Created. Don't thank me. Just stay in the box."*
> The narrator, shortly before everything goes wrong for it.

| | |
|---|---|
| **Genre** | Story-driven arcade survival |
| **Levels** | 12 rounds plus a finale |
| **Playtime** | About 5 to 10 minutes for a full run |
| **Platform** | Any modern browser, desktop and mobile |
| **Tech** | HTML5 Canvas, vanilla JavaScript, Web Audio API |
| **Size** | One file, roughly 43 KB, no dependencies |

## Features

<table>
<tr>
<td width="33%" valign="top">

**A story with an arc**

The block is created, wakes up, survives, rebels, and wins. Every level has its own rule, color and narrator line.

</td>
<td width="33%" valign="top">

**A narrator that talks back**

50+ lines that react to deaths, near misses, idling and even switching tabs.

</td>
<td width="33%" valign="top">

**Abilities that unlock**

Shield, dash, code fragments and a final reflect, each introduced with a card and a looping demo clip.

</td>
</tr>
<tr>
<td valign="top">

**Fresh dangers**

Orbs, homing shots and purple mines with warning circles.

</td>
<td valign="top">

**Rules that change**

Inverted controls, darkness, screen wrap, slippery ice, closing walls and hazards from below.

</td>
<td valign="top">

**Skill-based scoring**

Combo multiplier, perfect blocks and near misses, with Easy, Normal and Hard modes.

</td>
</tr>
<tr>
<td valign="top">

**Live-generated audio**

Procedural music that speeds up each round, plus a full set of sound effects.

</td>
<td valign="top">

**Glowing visuals**

Particles, screen shake, slow-motion moments and a cinematic ending.

</td>
<td valign="top">

**Polished menu**

Level select, saved progress, best score and a narrator eye that follows your cursor.

</td>
</tr>
</table>

## The story

```mermaid
flowchart LR
    A[Created] --> B[Awareness] --> C[Survival] --> D[Rebellion] --> E[Mayhem] --> F[Out of Bounds]
```

| Act | Rounds | What happens |
|---|---|---|
| **Created** | 1 | The block assembles from loose pixels. The narrator treats it as a test. |
| **Awareness** | 2 | The block pauses, sees the text box, and realizes someone made it. |
| **Survival** | 3-5 | The narrator tries to clean up its mistake. The block learns to protect itself. |
| **Rebellion** | 6-7 | The narrator panics. The block steals fragments of its code. |
| **Mayhem** | 8-11 | Ice, closing walls, flipped hazards, then everything at once. |
| **Out of Bounds** | 12 | The block fights back and reflects the final attacks at the narrator. |

> [!NOTE]
> The ending is a surprise. Beat the finale to see it.

![The story in six acts](assets/story.png)

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> or <kbd>Arrow keys</kbd> | Drag on the game |
| Shield (from round 3) | <kbd>Space</kbd> | Shield button |
| Dash (from round 5) | <kbd>Shift</kbd> | Dash button |
| Restart the current round | <kbd>R</kbd> | n/a |
| Pause | <kbd>P</kbd> | n/a |
| Mute | <kbd>M</kbd> | Sound button in the menu |
| Start / play again | <kbd>Enter</kbd> | Tap |
| Continue past an unlock card | <kbd>Enter</kbd> or <kbd>Space</kbd> | Tap |
| Back to the main menu (after the ending) | <kbd>Esc</kbd> | n/a |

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

Every round lasts about 20 seconds, except the finale, which lasts until you win. Each round also has its own arena color.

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

## Scoring and difficulty

- **Score** comes from time survived, near misses, perfect blocks and fragments.
- A **combo multiplier** (up to x2.0) builds as you chain near misses, perfect blocks and pickups. Dying resets it.
- Choose **Easy, Normal or Hard** from the main menu:

| Difficulty | Hazard speed and spawn rate |
|---|---|
| Easy | x0.8 |
| Normal | x1.0 |
| Hard | x1.3 |

- Your **best score**, **furthest round** and **which unlock cards you have seen** are saved in your browser (`localStorage`). The level select unlocks as you progress.

## A look inside the game

![Annotated game screen](assets/gameplay.png)

<sub>Illustration of the game screen: narrator box, round and score, shield and dash bars, code fragments, and a mine.</sub>

<details>
<summary><b>Key animation moments</b></summary>

<br>

![Animation storyboard](assets/animations.png)

<sub>Storyboard: assembling, awakening, shield, mine blast, reflect and the ending.</sub>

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
git clone https://github.com/ganeshdhami1863-hub/dodge-the-narrator.git
cd dodge-the-narrator
```

Then either **double-click `index.html`**, or serve it locally:

```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000
```

No Git? [Download the ZIP](https://github.com/ganeshdhami1863-hub/dodge-the-narrator/archive/refs/heads/main.zip), unzip it, and open `index.html`.

## Deploy with GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute your game is live at `https://ganeshdhami1863-hub.github.io/dodge-the-narrator/`.

Also works on Netlify, Vercel and Cloudflare Pages: just point them at the repo with no build command.

## How it works

The game is one HTML file with no dependencies.

```mermaid
stateDiagram-v2
    [*] --> title
    title --> play: Play
    play --> unlock: new ability
    unlock --> play: continue
    play --> dead: hit
    dead --> play: restart round
    play --> crash: round 6 cleared
    crash --> play: reboot
    play --> shatter: finale won
    shatter --> ending
    ending --> title: Esc
```

| Part | How |
|---|---|
| **Rendering** | One `<canvas>` (800 x 560) redrawn every frame with `requestAnimationFrame`. Glows use radial gradients and additive blending. |
| **Game loop** | `update(rd, dt)` and `draw()`. `rd` is real time and `dt` is scaled time, which is how slow-motion works. |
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

## FAQ and troubleshooting

<details>
<summary><b>The PLAY NOW button shows a 404 error</b></summary>

<br>

GitHub Pages is not turned on yet, or is still building. Go to **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save. Wait a minute, then try again. Make sure `index.html` is in the root of the repository.

</details>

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
<summary><b>How do I reset my progress?</b></summary>

<br>

Clear this site's data in your browser settings, or run this in the browser console:

```js
localStorage.removeItem('dtn'); localStorage.removeItem('dtnR'); localStorage.removeItem('dtnU');
```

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

You can also [report a bug or suggest a feature](https://github.com/ganeshdhami1863-hub/dodge-the-narrator/issues/new/choose).

## Community

<div align="center">

<a href="https://youtube.com/@fury-studio-india?si=xa7r4mlXZcv-LVa9"><img src="https://img.shields.io/badge/YouTube-Subscribe-ff0000?style=flat-square&amp;logo=youtube&amp;logoColor=white" alt="YouTube"></a>
<a href="https://discord.gg/2RAsaaKccF"><img src="https://img.shields.io/badge/Discord-Join-5865f2?style=flat-square&amp;logo=discord&amp;logoColor=white" alt="Discord"></a>
<a href="https://www.instagram.com/fury_studios_india?hvrq=YnVsdXlwd3RsdDZv"><img src="https://img.shields.io/badge/Instagram-Follow-e4405f?style=flat-square&amp;logo=instagram&amp;logoColor=white" alt="Instagram"></a>
<a href="https://www.linkedin.com/in/ganesh-dhami-b846263a5?utm_source=share_via&amp;utm_content=profile&amp;utm_medium=member_android"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=flat-square&amp;logo=linkedin&amp;logoColor=white" alt="LinkedIn"></a>

If you enjoy the game, a star on the repo helps a lot.

</div>

Created by **Ganesh Dhami** (team *wind breaker*). Thanks to everyone who plays and shares feedback.

## AI assistance disclosure

This game's code, visuals, music and sound effects, and documentation were created with **significant assistance from an AI assistant (Claude, by Anthropic)**.

No third-party images, fonts, audio files or libraries are used. All sounds and music are generated in the browser with the Web Audio API, and all graphics are drawn with code. The illustrations in `assets/` were generated from design files made for this project.

## License

Released under the MIT License. See the `LICENSE` file for details.

<div align="center">
<sub>Made for players who like talking back to narrators.</sub>
</div>
