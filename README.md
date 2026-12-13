# SkyfoStroi Project — Loading Screen

## GitHub Pages
1. Create a public GitHub repository.
2. Upload every file in this folder to the repository root.
3. Open Settings → Pages.
4. Choose Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. Your page will be available at `https://YOUR_USERNAME.github.io/REPOSITORY_NAME/`.

## Garry's Mod
Set the server loading URL to the published `loading.html` page:

```cfg
sv_loadingurl "https://YOUR_USERNAME.github.io/REPOSITORY_NAME/loading.html"
```

Keep `train.png`, `music.ogg`, and all six JPG backgrounds beside the HTML files.
The loading page retains the Garry's Mod callbacks for map details, file counts, current file, and status updates.
