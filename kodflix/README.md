## KodFlix – Netflix‑style OMDB Frontend

This is a React + Vite single‑page app that fetches movie data from the **OMDB API** using the API key `adb124d3` and displays it in a layout inspired by the Netflix landing page (hero banner + horizontal carousels).

### Features

- **OMDB integration**: Uses OMDB search endpoints to populate multiple categories (Trending, Action, Comedy, Horror, Drama, Sci‑Fi).
- **Netflix‑style UI**: Dark theme, hero section with featured movie, hover‑enlarge posters, and horizontally scrollable rows.
- **Search bar**: Type to search movies across OMDB with a debounced request.
- **Responsive design**: Works on desktop and scales down for tablet and mobile.

### Development

```bash
npm install
npm run dev
```

Then open the printed `http://localhost:5173` (or the Vite port shown in the terminal).

### Screenshot

The UI currently looks like this (screenshot captured from your running app):

`docs/kodflix-landing.png`

Add the screenshot file into `docs/kodflix-landing.png` in this repository to keep it under version control (the screenshot you provided in Cursor corresponds to this file). 

