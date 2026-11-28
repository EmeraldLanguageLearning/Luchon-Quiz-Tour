# Luchon Discovery Treasure Hunt – two-team quiz

Emerald Language Learning's walking treasure hunt in Bagnères-de-Luchon: a town part with two separate routes, then the Crémaillère Express gondola up to Superbagnères.

- **Website:** https://emeraldlanguagelearning.github.io/Emerald-Luchon-Quiz-Tour/ (GitHub Pages, served from `index.html`).
- **Teams:** each team opens the page on its own phone or tablet and picks **Team Aneto** or **Team Maladeta** (or opens `index.html?team=A` / `?team=M`). The two teams have different clues and routes and meet at the gondola station at the time the trainer gives them. Their letters together give the secret sentence.
- **Scores:** each device shows its own points and the other team's, refreshed every 30 seconds when online (only the team name and the points are shared). Trainer-only points (pitch, first to the sentence, late penalty) are on the Code tab.
- **Android app:** a WebView around the same `index.html`, copied into the app when the APK is built.

## Updating
- Replace `index.html` and push: the website updates, and **Actions → Build APK** builds a new APK (**Artifacts → LuchonTour-apk**).
- To publish a download link: **Actions → Publish APK release → Run workflow**, with the build run's ID and a tag such as `v1.0`.

## Licence

© 2026 Emerald Language Learning. Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (see [LICENSE](LICENSE)): you may copy, fork and adapt it for individual, non-commercial use with credit, but **commercial use is not allowed** without written permission. Map background © Google. Third-party material keeps its own licence.
