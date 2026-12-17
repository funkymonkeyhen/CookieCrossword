# Cookie Crossword

<p align="center">
  <img src="assets/images/title-placeholder.png" alt="Cookie Crossword" width="500">
</p>

<p align="center">
  A fun, cookie-themed word puzzle game!
  <br>
  Connect letters, discover words, and complete crossword-style puzzles.
</p>

---

## About the Game

Cookie Crossword is a browser-based word puzzle game where players connect letter cookies to form words and fill crossword-style boards.

Progress through levels, challenge yourself with daily puzzles, earn coins, create custom levels, and explore different ways to play.

The game is designed to work on desktop and mobile browsers.

## Game Modes

### <img src="assets/images/emoji-015-cookie.png" width="20" height="20" alt="Cookie"> Adventure Mode

Follow the main progression system and complete levels one by one. Earn points, advance through the game, and unlock new challenges.

### <img src="assets/images/emoji-006-round-pushpin.png" width="20" height="20" alt="Pin"> Choose a Level

Choose from available levels and replay puzzles whenever you want.

### <img src="assets/images/emoji-017-calendar.png" width="20" height="20" alt="Calendar"> Daily Challenge

Play a daily puzzle and try to maintain your daily streak. Come back each day for another challenge.

### <img src="assets/images/emoji-018-permanent-paper-sign.png" width="20" height="20" alt="Sign"> Endless Baking

Keep solving puzzles in an ongoing mode without following the regular level progression.

### <img src="assets/images/emoji-011-stopwatch.png" width="20" height="20" alt="Stopwatch"> Oven Timer

Race against a two-minute timer! Solve as many puzzles as possible before time runs out and try to beat your personal best.

### <img src="assets/images/emoji-019-card-index.png" width="20" height="20" alt="Cards"> Flash Cards

Create and study vocabulary decks. Practice words, review meanings, and make your own flash-card collections.

### <img src="assets/images/emoji-020-pencil.png" width="20" height="20" alt="Pencil"> Level Editor

Create your own crossword-style puzzles. Choose letters, add words, and build custom challenges to play and share.

### <img src="assets/images/emoji-021-wrapped-present.png" width="20" height="20" alt="Present"> Import Levels and Decks

Load custom level and flash-card deck files from your device.

### <img src="assets/images/emoji-022-camera.png" width="20" height="20" alt="Camera"> QR Level Scanner

Scan QR codes to load and play shared custom levels.

---

## Features

- Cookie-themed graphics and animations.
- Crossword-style word puzzles.
- Multiple game modes.
- Helpful hints.
- In-game coins and rewards.
- Score and XP progression.
- Daily challenge streaks.
- Personal best tracking.
- Sound effects and background music.
- Multiple visual themes.
- Custom level creation.
- Flash-card deck creation.
- Import and export support.
- QR code level sharing.
- Responsive layout for different screen sizes.
- Automatic progress saving.
- Settings to customize the experience.

## No Ads. No Microtransactions.

Cookie Crossword is designed to be completely free to play.

- No advertisements.
- No microtransactions.
- No in-game purchases.
- No subscriptions.
- No paid game modes.
- No paywalls.

There are no interruptions from advertisements and no pressure to spend money.

All gameplay rewards, including coins, are earned through playing the game.

---

## Add Cookie Crossword to Your Website

Cookie Crossword is a browser-based game that can be hosted on your own website.

You can publish it on your website, host it through GitHub Pages, or embed it inside an existing webpage.

### Option 1: Host It on Your Website

1. Download or clone this repository.
2. Upload `index.html` to your website.
3. Upload the entire `assets` folder.
4. Keep the original folder structure.
5. Open the URL where you uploaded the game.

For example:

`https://yourwebsite.com/cookie-crossword/`

Your visitors can now play Cookie Crossword directly from your website.

### Option 2: Embed It Using an iframe

Already have a website? You can embed Cookie Crossword directly into one of your pages.

Add this HTML to your webpage:

```html
<iframe
    src="https://yourwebsite.com/cookie-crossword/"
    title="Cookie Crossword"
    width="100%"
    height="800"
    style="border: none; max-width: 100%;"
    allow="fullscreen"
    loading="lazy">
</iframe>
```

Replace the URL with the address where you hosted your copy of Cookie Crossword.

You can adjust the height and width to fit your website.

**Note:** Your hosting provider must allow iframe embedding.

### Option 3: Free Hosting with GitHub Pages

You can host Cookie Crossword for free using GitHub Pages.

1. Create a GitHub repository.
2. Upload the game files.
3. Open your repository's **Settings**.
4. Navigate to **Pages**.
5. Select your main branch.
6. Select the root directory.
7. Save your settings.

GitHub will publish your game at an address similar to:

`https://username.github.io/repository-name/`

Your game will be accessible through that URL.

---

## Run Locally

You can also run Cookie Crossword directly on your computer.

1. Download the repository.
2. Extract the ZIP file.
3. Open the project folder.
4. Start a local web server.

For example, using Python:

```bash
python -m http.server 8000
```

Then open:

`http://localhost:8000`

Make sure `index.html` and the `assets` folder remain together.

---

## Progress Saving

Cookie Crossword automatically saves gameplay progress using browser local storage.

This includes information such as:

- Completed levels.
- Current level progression.
- Coins and XP.
- Scores and personal bests.
- Daily streak information.
- Gameplay statistics.

Progress is stored locally in the browser and does not automatically synchronize between devices.

### Clear Progress

A Clear Progress button is available in Settings.

It allows players to restart their game with a confirmation step.

Clearing progress resets gameplay progression while preserving custom levels and saved custom decks.

---

## Assets

Game graphics and audio are stored in the `assets` directory.

```text
assets/
├── audio/
│   ├── background-music-placeholder.wav
│   ├── sfx-click-placeholder.mp3
│   ├── sfx-correct-placeholder.mp3
│   └── sfx-level-complete-placeholder.mp3
│
└── images/
    ├── background-texture-placeholder.jpg
    ├── title-placeholder.png
    ├── emoji-001-house-building.png
    ├── emoji-002-gear.png
    └── ...
```

Keep the assets directory intact when hosting or moving the game.

---

## Credits

Word definitions are based on WordNet, developed by Princeton University.

---

<p align="center">
  <img src="assets/images/emoji-dynamic-cookie.png" width="28" height="28" alt="Cookie">
  <br>
  <strong>Thanks for playing Cookie Crossword!</strong>
  <br>
  Bake words, solve puzzles, and have fun!
</p>
