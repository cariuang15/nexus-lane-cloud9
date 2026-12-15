# Nexus Lane — Crystal Defense

A brand-new lane-defense arena mini game built for the **Cloud9 x JetBrains:
Sky's The Limit Hackathon 2026** (Best Mini Game category). Inspired by the
lane-pushing fantasy of MOBA games, with 100% original art drawn in code —
no third-party assets.

You are the lone champion defending the **Nexus Crystal** at the end of the
lane. Enemy waves march down the lane toward it, growing stronger every wave.
Two crystal turrets help you hold the line. Clear a wave, pick 1 of 3
upgrades, and survive as long as you can. A boss arrives every 5 waves.

## How to play

Open `index.html` in any modern desktop browser — that's it. Single file,
no build step, no network requests, works offline.

| Input | Action |
|---|---|
| WASD | Move |
| Mouse | Aim |
| Click / Space | Attack |
| Q | Dash toward cursor |
| E | Nova (AoE damage + slow) |
| R | Ultimate: Crystal Judgment (hits every enemy) |
| 1 / 2 / 3 | Pick upgrade after a wave |
| P | Pause |
| M | Mute |

## Features

- Endless scaling waves: minions, runners, ranged spitters, brutes,
  splitters, and a crowned boss every 5 waves
- Champion leveling with XP, gold, crits, piercing and multi-shot builds
- 10 stackable upgrades, choose 1 of 3 after every wave
- Two auto-firing crystal turrets, screen shake, particles, floating
  damage numbers, WebAudio sound effects (no audio files)
- Menu, pause, game-over and score screens

## Built with

HTML5 Canvas + vanilla JavaScript in a single `index.html` (23 KB).
Developed and tested in a JetBrains-style workflow: syntax-checked with
Node, smoke-tested headlessly (wave clear → upgrade → next wave), and
rendered/screenshot-verified in headless Chromium.

## Screenshots

![Main menu](screenshot-menu.png)

![Wave 1 gameplay](screenshot-gameplay.png)
