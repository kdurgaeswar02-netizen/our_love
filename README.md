## Love Tree (Customized)

A romantic, responsive single-page site that grows a love tree, shows a live timer of your togetherness, types your poem, and displays a bottom-centered image on the canvas. Music attempts to autoplay and keeps spinning the music icon while playing.

### Features
- Animated love tree with blossoms and falling petals (clean red/white palette)
- Live timer since your start date (top-left on the canvas)
- Poem rendered on the canvas, just below the timer
- Transparent image displayed at the bottom center of the canvas when the poem starts
- “Touch My Heart” prompt that disappears once you tap/click the heart
- Mobile-first responsive layout; desktop preview mirrors mobile layout
- Tree grows 1% larger for every full year since the configured start date

### Quick Start
1. Clone or download this repository.
2. Open `index.html` directly in a modern browser (Chrome/Firefox/Edge/Safari).
   - For best results (autoplay), serve with a simple static server:
     - Python 3: `python -m http.server 8080`
     - Node: `npx serve .` or `npx http-server -p 8080`
3. Visit `http://localhost:8080` and tap/click the heart to start the animation.

### Customize

1) Configure your story in `config.js`:
```js
var config = {
  lines: [
    "My dearest beloved,",
    "She shelters me with unwavering care, never deterred.",
    "How could her love endure my storms and flaws?",
    "Her gentle heart is my lifetime refuge.",
    "I wonder if she knows my longing to deserve her.",
    "My dearest, she is my only one.",
    "I will love her forever...",
  ],
  date: "2024-03-01T00:00:00", // Format: YYYY-MM-DDTHH:MM:SS
  names: ["Nani", "Munni"]
}
```

2) Replace the canvas image (transparent PNG recommended):
- Put your image at `index_files/image.png` (keep the same filename)
- The image appears bottom-centered on the canvas when the poem starts

3) Replace the background music:
- Put your track at `index_files/music.mp3` (keep the same filename)
- Autoplay is attempted on load and on first gesture; browsers may block autoplay depending on settings

4) Colors and style tweaks:
- Global styles live in `index_files/default.css`
- Petal/color logic and canvas animation live in `index_files/love.js` and inline script in `index.html`

### Layout Details
- The stage (tree canvas) appears first
- Timer is fixed to the top-left of the canvas, poem starts just below it
- The image is anchored to the canvas bottom center and sized responsively
- Poem and timer are rendered inside the canvas container so the preview matches mobile

### Yearly Growth
In `index.html`, a growth scale is computed so the heart/tree scales by +1% per full year since `config.date`:
```js
var yearsElapsed = Math.floor((+new Date() - +new Date(config.date)) / (365 * 24 * 60 * 60 * 1000));
var growthScale = 1 + 0.01 * Math.max(0, yearsElapsed);
```

### Deploy (GitHub Pages)
1. Commit and push this repo to GitHub
2. In your repo settings → Pages → set Source to `main` / root
3. Wait for it to publish, then share the Pages URL

### Notes
- Autoplay depends on browser policy; we attempt immediate and fallback play on first user interaction
- Heavy canvas animations can be CPU/GPU intensive on older devices

### Credits
Based on the original idea/templates by AJLoveChina. This version has been translated, restyled, and extended for responsiveness and customization.

<<<<<<< HEAD

>>>>>>> origin/main
