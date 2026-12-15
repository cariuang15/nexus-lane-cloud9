# Devpost submission text — Cloud9 x JetBrains: Sky's The Limit Hackathon 2026

- Category: Best Mini Game
- Deadline: 13 Jan 2027, 02:00 WIB
- Status: game built and tested locally 15 Dec 2026; NOT yet submitted
  (hackathon registration handled separately).
- Repo: https://github.com/cariuang15/nexus-lane-cloud9
- Demo video: `demo-nexus-lane.mp4` (81 seconds, 1280x720, English
  slides + real gameplay screenshots, no narration) — upload to
  YouTube/Vimeo and paste the link in Devpost before submitting.

Project name: Nexus Lane — Crystal Defense

Tagline: One champion, one lane, one crystal — hold the Nexus against
endless waves.

## Inspiration
I love the lane-pushing tension of MOBA games: minion waves marching down
a lane, turrets holding the line, a champion leveling up and choosing
builds, and everything revolving around protecting the crystal at the end.
Nexus Lane distills that fantasy into a fast, pick-up-and-play mini game
that runs anywhere in a browser, with all-original art drawn in code.

## What it does
You play a lone champion defending the Nexus Crystal. Enemies march down
the lane in endless, scaling waves — minions, fast runners, ranged
spitters, tanky brutes, splitters that burst into runners, and a crowned
boss every 5 waves. Two crystal turrets auto-fire to help you. You move
with WASD, aim with the mouse, attack with click/Space, dash with Q,
unleash a slowing Nova with E, and call down Crystal Judgment with R.
Kills grant gold, XP and levels; after every cleared wave you choose 1 of
3 upgrades from a pool of 10 (multi-shot, piercing, crit, regeneration,
crystal repair and more) and build your champion your way. The run ends
when you or the crystal falls — score, wave and kills are tracked.

## How we built it
A single self-contained `index.html` (23 KB): HTML5 Canvas rendering,
vanilla JavaScript game loop, original shape-drawn art with glow and
particle effects, and WebAudio sound effects synthesized in code — no
images, no audio files, no libraries, no network requests, works offline.
Developed with an AI assistant in a JetBrains-style edit-test loop:
syntax-checked with Node, smoke-tested headlessly (start → wave clear →
upgrade choice → next wave), and screenshot-verified in headless Chromium.

## Challenges we ran into
Balancing the lane so early waves teach the controls but later waves
still threaten both the champion and the crystal; making six enemy types
readable at a glance with only shapes and colors; and keeping everything
in one file with zero external assets.

## Accomplishments that we're proud of
A complete game loop — menu, waves, boss fights, leveling, build choices,
pause and game over — in one 23 KB file that opens instantly in any
browser, with juicy feedback: screen shake, particles, floating damage
numbers and crit highlights.

## What we learned
How much game feel comes from small things: hit flashes, slow effects,
cooldown readouts and upgrade choices that actually change how you play.

## What's next
A second lane, champion select with different ability kits, online
leaderboard, and touch controls for mobile.

Built with: HTML5, Canvas, JavaScript, WebAudio
