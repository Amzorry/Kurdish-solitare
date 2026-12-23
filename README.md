# ☼ Sun of the Mountains — Kurdish Solitaire

**A heritage-inspired, multilingual Klondike Solitaire game celebrating Kurdish culture.**

Sun of the Mountains is a browser-based Solitaire game built around an original Kurdish-inspired visual deck. It combines familiar Klondike gameplay with custom vector emblems, six table themes, responsive layouts, touch and mouse drag-and-drop, fullscreen play, and seven interface languages.

> **Play locally:** Download `index.html` and open it in a modern browser.  
> **Host on GitHub Pages:** Publish the repository and use the repository root as the Pages source.

---

## Table of contents

- [About the game](#about-the-game)
- [Features](#features)
- [Languages](#languages)
- [Themes and visual design](#themes-and-visual-design)
- [How to play](#how-to-play)
- [Controls](#controls)
- [Responsive design and fullscreen](#responsive-design-and-fullscreen)
- [Offline use and storage](#offline-use-and-storage)
- [Run locally](#run-locally)
- [Deploy with GitHub Pages](#deploy-with-github-pages)
- [Project structure](#project-structure)
- [Technology](#technology)
- [Accessibility and localization notes](#accessibility-and-localization-notes)
- [Known limitations](#known-limitations)
- [Contributing](#contributing)
- [Credits and cultural note](#credits-and-cultural-note)
- [License](#license)

---

## About the game

**Sun of the Mountains** reimagines classic Klondike Solitaire with a visual identity inspired by Kurdistan and Kurdish heritage. Instead of photographic card faces, the deck uses original vector-style emblems representing cultural, musical, natural, architectural, and decorative motifs.

The game keeps the familiar 52-card deck, four standard suits, and classic Klondike rules. Its interface is designed to work on phones, tablets, and desktop browsers, with both touch and mouse interaction.

The project is intended as a small cultural tribute and a playable, self-contained web game. It is not an official product of any Kurdish institution or organization.

## Features

### Solitaire gameplay

- Classic **Klondike Solitaire** with a standard 52-card deck.
- Seven tableau columns and four suit foundations.
- Choose **Draw 1** or **Draw 3** stock behavior.
- Draw from the stock and recycle the waste pile when the stock is empty.
- Move a single card or a valid descending alternating-color sequence.
- Build foundations upward from Ace through King, by suit.
- Only a King (or a King-led valid sequence) can fill an empty tableau column.
- Automatic foundation move helper.
- Move hints.
- Undo the previous move.
- Restart the current deal or start a new shuffled deal.
- Score, move counter, elapsed timer, and best-score display.
- Win detection and a completion screen.

### Kurdish-inspired emblem deck

The card faces retain standard ranks and suits, while their artwork uses custom vector emblems inspired by Kurdish and Kurdistan heritage, including:

- The 21-ray sun.
- The Kurdistan flag.
- Zagros mountain landscapes.
- Erbil Citadel.
- Hawraman village architecture.
- Kurdish-inspired woven and kilim geometry.
- Pomegranate.
- Zagros oak.
- Mountain ibex.
- Newroz flame.
- Daf drum.
- Tanbur.
- Tulip-inspired ornament.

The card back uses a coordinated decorative design. Emblems are embedded in the HTML, so the card artwork does not need to be downloaded from an image host.

### Six visual themes

1. **Classic Green** — familiar Solitaire green.
2. **Highland Emerald** — deep forest green and heritage-inspired gold.
3. **Royal Burgundy** — rich burgundy tones.
4. **Midnight Blue** — dark blue palette.
5. **Desert Sand** — warm earth and sand colors.
6. **Plum Twilight** — deep purple palette.

The card suits preserve conventional playing-card colors: hearts and diamonds are red; clubs and spades are black.

### Seven interface languages

The game includes a first-launch language chooser and a language control for changing the selection later.

| Language | Script / direction |
|---|---|
| English | Latin, left-to-right |
| Bahdini | Arabic-based Kurdish script, right-to-left |
| Sorani | Arabic-based Kurdish script, right-to-left |
| Kurmanji | Latin, left-to-right |
| Arabic | Arabic, right-to-left |
| Turkish | Latin, left-to-right |
| Persian | Persian, right-to-left |

Bahdini is presented in the Arabic-based script selected for this edition. Kurdish spelling and vocabulary can vary by locality and writing convention; community review and native-speaker corrections are welcome.

The interface translations cover the main game controls, status labels, help/rules, emblem descriptions, game announcements, language chooser, and win screen. Some browser-native UI and operating-system prompts remain controlled by the browser.

### Phone, tablet, and desktop support

- Responsive layout for narrow and wide screens.
- Touch-friendly controls.
- Touch-and-hold drag interaction on phones, with a visible lifted-card preview.
- Mouse drag-and-drop on desktop.
- Tap-to-select and tap-to-move as an alternative to dragging.
- Layout recalculates when the viewport changes or the device rotates.
- Compact fullscreen layout prioritizes the card table and hides nonessential introductory content and new-game/restart controls while fullscreen is active.
- Fullscreen button remains available to exit fullscreen.

---

## How to play

The objective is to move all 52 cards to the four foundation piles.

### Tableau

- Build cards downward in descending rank.
- Alternate red and black suits.
- Example: a black 9 can be placed on a red 10.
- You may move a valid face-up sequence together.
- An empty tableau column can only be started with a King or a valid sequence led by a King.

### Foundations

- Each foundation is dedicated to one suit.
- Start each foundation with an Ace.
- Build upward in the same suit: Ace, 2, 3 … Queen, King.
- You win when all 52 cards have been moved to the foundations.

### Stock and waste

- Select **Draw 1** to turn over one stock card at a time.
- Select **Draw 3** to turn over up to three stock cards at a time.
- The playable top waste card can be moved to a tableau column or foundation.
- When the stock is empty, select it to turn the waste pile back into the stock.

### Helpful tools

- **Undo:** Reverses the most recent move.
- **Hint:** Highlights or announces a possible move when one is available.
- **Auto:** Moves eligible cards to their foundations.
- **Restart:** Resets the current deal without shuffling a new one.
- **New game:** Starts a new shuffled deal.

### Scoring

The game uses a simple Klondike-style score:
- Moving a card to a foundation earns 10 points.
- Moving a waste-pile card to the tableau earns 5 points.

The displayed timer tracks the current deal. Best-score persistence depends on browser storage being available.

---

## Controls

### Touchscreen

- Tap a face-up card, then tap a valid destination; or
- Touch and hold a face-up card until it lifts, drag it, and release over a valid destination.
- Tap the stock to draw cards.
- Use the on-screen controls for undo, hint, auto, draw mode, theme, language, and fullscreen.

### Mouse

- Click and drag a face-up card or valid sequence to a destination.
- Click the stock to draw.
- Use the toolbar buttons for game actions.

### Keyboard shortcuts

| Key | Action |
|---|---|
| `N` | Start a new game |
| `Z` | Undo |
| `H` | Show a hint |
| `F` | Toggle fullscreen |
| `Space` | Draw from the stock |

Keyboard shortcuts may not be available while focus is inside a text field or another browser-controlled input.

---

## Responsive design and fullscreen

The game is designed to adapt to the available viewport:

- **Portrait phones:** Compact controls and a seven-column card layout.
- **Landscape phones:** Uses the wider viewport and recalculates card and pile spacing.
- **Tablets and desktops:** Expands the board and controls for larger screens.
- **Fullscreen:** Uses the browser fullscreen API when available, with a CSS-based fallback for browsers that do not provide it. The fullscreen layout removes introductory copy and selected controls to give more room to the board.

Some mobile browsers restrict fullscreen behavior when a page is opened from a local file or a content URI. If fullscreen is unavailable, open the game through a normal browser tab or a hosted HTTPS page.

---

## Offline use and storage

The game is delivered as a **single self-contained HTML file**:

- CSS is embedded in the document.
- JavaScript is embedded in the document.
- The vector card emblems are embedded in the document.
- No build step, package manager, server, or external image service is required to play.

The game attempts to save preferences and records in browser `localStorage`, including the selected language, selected theme, and best-score data. Browser privacy settings, private browsing, or opening local files through certain Android content providers may prevent persistent storage. In that case, the game should still run, but preferences or records may reset after closing it.

The page imports optional web fonts from Google Fonts. If those fonts cannot be reached, the browser uses fallback fonts.

---

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Choose a language when the first-launch chooser appears.
4. Start a game and select a theme from the toolbar.

No installation is required.

### Recommended browsers

Use a recent version of Chrome, Firefox, Edge, or Safari. For the best mobile experience, open the game in a full browser rather than an in-app document preview.

---

## Deploy with GitHub Pages

1. Create a new GitHub repository.
2. Add `index.html`, `README.md`, and the other project documentation.
3. Push the files to the repository's default branch.
4. Open **Settings → Pages** in the repository.
5. Under the build and deployment settings, choose **Deploy from a branch**.
6. Select the default branch and the `/ (root)` folder, then save.
7. Wait for GitHub Pages to publish the site.
8. Open the Pages URL shown in the repository settings.

Because the game is a static HTML application, no backend or server-side runtime is needed.

---

## Project structure

```text
Sun-of-the-Mountains/
├── index.html        # Complete game: HTML, CSS, JavaScript, translations, and vector emblems
├── README.md         # Project overview and documentation
└── ATTRIBUTION.md    # Artwork and project attribution notes
```

The game is intentionally kept in one HTML file to make local use and static hosting straightforward.

---

## Technology

- **HTML5** for the page structure.
- **CSS3** for themes, responsive layout, card design, and fullscreen presentation.
- **Vanilla JavaScript** for Klondike rules, card state, input handling, translations, and game UI.
- **Inline SVG/vector artwork** for the Kurdish-inspired card emblems.
- **Browser APIs** including Pointer Events, Fullscreen API (where supported), viewport events, timers, and local storage (where available).

There is no framework, bundler, database, or server dependency.

---

## Accessibility and localization notes

- Controls include accessible labels where implemented.
- The game supports keyboard shortcuts in addition to touch and mouse interaction.
- Arabic-script language layouts use right-to-left text direction while keeping the card tableau in its normal left-to-right game order.
- Keyboard shortcut labels are isolated from right-to-left text to preserve their reading order.
- Bahdini and other Kurdish translations are community-reviewable; please report awkward wording, spelling differences, or dialect preferences with the language and the exact interface text.

---

## Known limitations

- The project is a single-player Klondike game; it does not include online multiplayer, accounts, leaderboards, cloud synchronization, or an AI opponent.
- Fullscreen availability is determined by the browser and how the page is opened.
- Local preference and best-score persistence depends on browser storage permissions.
- The language packs are bundled in the game, but translations—especially regional Kurdish wording—may need further native-speaker review.
- The optional web fonts require internet access; system fallback fonts are used when they are unavailable.

---

## Contributing

Suggestions, bug reports, translations, and improvements are welcome.

When reporting a bug, include:
- Browser and operating system.
- Phone, tablet, or desktop screen size.
- Selected language and theme.
- Whether the issue occurs in portrait, landscape, or fullscreen.
- Steps to reproduce the problem.

For translation contributions, include the language, script, exact current text, suggested replacement, and a short explanation if the wording is dialect-specific.

Please keep cultural symbols and references respectful, accurately described, and clearly distinguished from official national or institutional branding.

---

## Credits and cultural note

**Sun of the Mountains** is a small independent project inspired by Kurdish culture, landscapes, music, architecture, and decorative traditions.

The deck's emblems are original vector-style illustrations embedded in the game. They are inspired by cultural motifs; they should not be interpreted as historically authoritative reproductions or official logos unless explicitly identified as such.

The game is an independent fan-made cultural project and is not affiliated with or endorsed by any government, political party, cultural institution, or card-game publisher.

---

## License

No software license has been declared for this repository in this README. Before making the project public or accepting contributions, choose and add a license file such as `LICENSE`.

If you want others to freely reuse, modify, and redistribute the code, consider selecting an appropriate open-source license. Make sure any future third-party assets and fonts have compatible licenses and are attributed as required.
