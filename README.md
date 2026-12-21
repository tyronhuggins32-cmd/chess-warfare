# Chess Warfare — City Arena

A browser-based 3D chess battlefield. The visible environment is a large urban street; the standard 8×8 movement grid is invisible beneath the road.

## Play
- Open `index.html` in a modern browser, or publish the repository with GitHub Pages.
- Select a piece, then select one of its glowing legal destinations.
- Ivory moves first.
- Pawns are intentionally excluded. Each side starts with the eight back-rank pieces.
- Use the mouse wheel to zoom. Right-click and drag to pan the camera. On mobile, tap pieces and destinations.

## Publish as a website with GitHub Pages
1. Open the repository **Settings**.
2. Open **Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select **main** and **/(root)**, then save.
5. After GitHub finishes deploying, the Pages URL appears in the Pages settings.

The scene uses Three.js from a public CDN, so an internet connection is needed when loading the 3D engine.
