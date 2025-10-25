# Ling Chieh Meng — Portfolio (Static Site)

A minimal, high‑fashion portfolio inspired by Phoebe Philo aesthetics: monochrome, generous whitespace, and quiet micro‑interactions.

## Structure
- `index.html` — single‑page portfolio (Hero, Selected Work, Profile, Contact)
- `styles.css` — minimal typography & layout + reveal animations
- `script.js` — IntersectionObserver scroll‑reveal + smooth anchor scroll
- `assets/` — put your images here (replace placeholders). You can also drop your PDFs here and update links in `index.html`.

## Replace content
1. Add hero media: replace `.kv` or card images with your own artwork in `/assets` and set as background via CSS, e.g.
   ```css
   .kv { background-image: url('./assets/hero.jpg'); background-size: cover; background-position: center; }
   .card:nth-child(1) .card-media { background-image: url('./assets/dyson-airstrait.jpg'); background-size: cover; background-position: center; }
   ```
2. Update copy in `index.html` (metrics, descriptions).

## Optional: add Google Analytics (GA4)
Insert GA snippet before `</head>` in `index.html`.

## Deploy to Vercel (recommended)
### One‑click (UI)
1. Create a new GitHub repo and push these files.
2. Go to vercel.com → New Project → Import your repo → Framework: **Other** (static).
3. Build settings: 
   - Build Command: **None**
   - Output Directory: **/** (root)
4. Deploy. Bind your custom domain if needed.

### CLI
```bash
npm i -g vercel
vercel login
vercel deploy /path/to/ling-portfolio-site
```

## Notes
- No build step needed (pure HTML/CSS/JS).
- For motion power users: you can add GSAP or Lottie via CDN in `index.html`.
