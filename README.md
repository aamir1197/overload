# Overload

**[Try it live →](https://aamir1197.github.io/overload/)**

![Overload: the barbell loads plates as you focus](docs/screenshot.png)

Progressive overload for your focus. Overload is a gamified deep-work timer: every day you hit your focus target (a "lift"), tomorrow's target gets 1% heavier.

Start at 25 minutes a day. Hit it daily and the bar grows 1% per lift, reaching about 4 hours a day after roughly 230 lifts. Miss a day and the target holds.

## How it plays

- **The barbell:** each focus block loads competition plates onto a barbell live. Hitting the day's target lifts the bar, with confetti and sound.
- **XP and ranks:** you earn 10 XP per focused minute. Your streak multiplies it by up to 2×, and a full uninterrupted block adds 20%. Ranks run Rookie, Iron, Bronze, Silver, Gold, Platinum, Diamond, Titan and Legend.
- **Loot bags:** a bag drops after every block of 10+ minutes. Bags hold plate skins, titles, double-XP tokens and rest-day passes. A pass saves your streak on a missed day. Longer streaks raise the odds of rare drops, and every eighth bag is Epic or better.
- **Daily contract:** three quests a day. Complete all three for a guaranteed Epic bag.
- **Tracking:** a compounding curve (1.01^365 = 37.8×), a 16-week heatmap and time by tag.
- **Sharing:** a squad leaderboard and a shareable brag card.

## The maths

Focus power = 1.01^n

- **1.01** is the base: 1 (your current level) plus 0.01 (a 1% gain per lift).
- **n** is the number of lifts, meaning days you hit your target.
- **Focus power** is how many times stronger your focus is than on day 1.

Tomorrow's bar = today's bar × 1.01, capped at 240 minutes. The bar only grows after a successful lift.

## Running it

It's a single self-contained `index.html` file. Open it in a browser, or serve it with GitHub Pages.

Run outside Claude, Overload saves progress in your browser's local storage. When it runs as a Claude artifact, it also gets:

- cloud sync across devices
- the live squad leaderboard
- image export of the brag card
- installation as a desktop app, with a menu-bar timer, block-end notifications and an Alt+Shift+F global start/pause shortcut

Space starts and pauses a block.
