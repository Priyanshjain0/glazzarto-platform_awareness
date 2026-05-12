# Glazzarto Awareness Portal

Employee awareness website for Glazzarto Technologies Private Limited.

## Setup & Run

```bash
# Install dependencies
npm install

# Development server (localhost:3000)
npm start

# Production build
npm run build
```

## Deploy Options

### Option 1: Netlify (Free & Easy)
1. Run `npm run build`
2. Go to netlify.com → "Add new site" → "Deploy manually"
3. Drag & drop the `build/` folder
4. Done! You get a free URL.

### Option 2: Vercel (Free & Easy)
```bash
npm install -g vercel
vercel --prod
```

### Option 3: GitHub Pages
```bash
npm install --save-dev gh-pages
```
Add to package.json: `"homepage": "https://yourusername.github.io/glazzarto-awareness"`
Then: `npm run build && npx gh-pages -d build`

### Option 4: Any Static Host
Run `npm run build` — upload the `build/` folder to any static host.

## Customize Cases
Edit `src/data.js` to add/modify cases, red flags, and evidence.

## Tech Stack
- React 18
- No external UI libraries (pure CSS-in-JS)
- Google Fonts (IBM Plex Mono, Playfair Display, Source Serif 4)
# glazzarto-platform_awareness
