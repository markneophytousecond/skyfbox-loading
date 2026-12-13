# SkyfoStroi Loading Screen v2

## Required files
Place these two audio files in the same folder as `index.html` and `loading.html`:
- `music1.ogg`
- `music2.ogg`

The page shuffles the two tracks, plays them in randomized order, displays the matching Now playing label, then reshuffles and repeats. It attempts autoplay. If the browser blocks autoplay, use the **ENABLE MUSIC** button.

## GitHub Pages
1. Upload all files in this folder to the root of a public GitHub repository.
2. Open Settings → Pages.
3. Select Deploy from a branch → `main` → `/ (root)` → Save.
4. Loading URL: `https://YOUR_USERNAME.github.io/REPOSITORY_NAME/loading.html`

## Garry's Mod
```cfg
sv_loadingurl "https://YOUR_USERNAME.github.io/REPOSITORY_NAME/loading.html"
```

The page keeps the Garry's Mod loading callbacks for map name, download progress, current file, and connection status.
