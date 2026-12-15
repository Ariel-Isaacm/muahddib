# muahddib
# Photo gallery

A static photo gallery for GitHub Pages. There's no build step and nothing to install.
Put images in `photos/`, push, and GitHub Pages builds the gallery for you.

## Files

| File          | What it is                                               |
|---------------|----------------------------------------------------------|
| `_config.yml` | Site title, description and your name. Edit these.       |
| `index.html`  | The gallery page. It lists every image in `photos/`.     |
| `style.css`   | Dark theme, masonry grid, lightbox.                      |
| `photos/`     | Your images (`.jpg .jpeg .png .webp .gif .avif`).         |

## Publish it

1. Create a new **public** repository on GitHub. Name it `<your-username>.github.io` if you want the site at
   `https://<your-username>.github.io`. Any other name works too and puts the site at
   `https://<your-username>.github.io/<repo-name>/`.
2. Push these files:
   ```bash
   git init
   git add .
   git commit -m "Photo gallery"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<repo-name>.git
   git push -u origin main
   ```
3. On GitHub go to **Settings → Pages**. Under **Build and deployment**, set *Source* to **Deploy from a branch**, then pick
   branch **main** and folder **/ (root)**, and save.
4. After about a minute the site appears at the URL shown on that page.

## Add photos

Copy images into `photos/`, then commit and push. The site updates by itself.

- **Captions** come from the file name: `2026-06-beach-sunset.jpg` shows as "2026 06 beach sunset".
- **Order:** the list is sorted by file name, Z to A. A date prefix (`2026-06-…`) puts the newest photos first.
- **Size:** export at about 2000px on the long edge, as JPEG at roughly 80% quality. Phone and camera originals are slow to
  load, and GitHub caps a single file at 100 MB.
- **Privacy:** photos from phones often carry GPS location in their EXIF data. Remove it before you publish if that matters
  to you. On macOS, Preview's **Tools → Show Inspector** lets you remove location info; exporting from Photos lets you turn
  location off too.
