# car 2 Racing

A simple 3D browser racing game built with Three.js.

## Run locally
Because this project uses JavaScript modules, open it through a local web server (not by double-clicking the HTML file).
For example, with Python installed:
```bash
python -m http.server 8000
```
Then open http://localhost:8000

## Publish free with GitHub Pages
1. Sign in to GitHub and create a new **public** repository named `car-2-racing`.
2. Upload `index.html` to the repository root (top level).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait a few minutes. Your game address will be:
   `https://YOUR-USERNAME.github.io/car-2-racing/`

The game loads Three.js from jsDelivr, so the player needs an internet connection.
Controls: arrow keys / A-D on desktop; on-screen arrow buttons on mobile.
