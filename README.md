# Tulip Bouquet — browser version

This folder adapts the original Pygame tulip animation for Pygbag, which runs Pygame projects in modern browsers using WebAssembly.

## Publish it so it has a shareable link

1. Sign in to GitHub and create a **new public repository** (for example, `tulip-bouquet`).
2. Upload **all the contents of this folder** to the repository, keeping `main.py` and the `.github/workflows/` folder in the repository root.
3. Open the repository's **Settings → Actions → General**. Under Workflow permissions, allow read and write permissions, then save.
4. Open **Actions** and run the **Build and publish Tulip Bouquet** workflow (or wait for it to run after upload).
5. Open **Settings → Pages** and set the publishing source to the `gh-pages` branch if the workflow has created it.
6. When the Pages deployment finishes, your link will be:
   `https://YOUR-GITHUB-USERNAME.github.io/YOUR-REPOSITORY-NAME/`

Replace the two uppercase parts with your GitHub username and repository name.

## Controls

- The animation starts automatically.
- Space pauses/resumes (if a keyboard is connected).
- R restarts the animation.
- Esc exits (where supported).

## Notes

- The browser version keeps the animation and omits desktop MP4 export controls.
- The first browser load can take longer because the Pygbag runtime is downloaded and cached.
- Pygbag supports pygame-ce; this project declares `pygame-ce` and `numpy` as browser dependencies.
