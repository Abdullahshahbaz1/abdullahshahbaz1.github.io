# Personal homepage

Plain HTML + CSS, no build step. Open `index.html` in a browser to preview.

## Fill in
- Yellow-highlighted parts are placeholders: replace the text, then remove `class="todo"`.
- Add `photo.jpg` (square, ~500px) and `cv.pdf` to this folder.
- Project thumbnails: replace `<div class="thumb">EEG</div>` with `<div class="thumb"><img src="images/x.png"></div>`.

## Publish free on GitHub Pages (URL: https://abdullahshahbaz1.github.io)
1. On github.com, create a **public** repo named exactly `abdullahshahbaz1.github.io`.
2. Upload `index.html`, `style.css`, `photo.jpg`, `cv.pdf` (Add file → Upload files → Commit).
3. Repo → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)` → Save.
4. After ~1 minute the site is live at `https://abdullahshahbaz1.github.io`. Share that link.

Or from this folder with git:
```
git init
git add .
git commit -m "Homepage"
git branch -M main
git remote add origin https://github.com/Abdullahshahbaz1/abdullahshahbaz1.github.io.git
git push -u origin main
```
