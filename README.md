# Paper Pilot — Sky Challenge

A mobile-first paper-airplane distance game prototype.

## Play
Open the GitHub Pages site after deployment. On Android, use your browser's **Add to Home screen** option to install the web app.

## Gameplay
- Choose a launch angle and throw your paper plane.
- Collect crystals during flight.
- Use boost and spend crystals on flight upgrades.
- Track your best distance and local leaderboard.

## Included
- Responsive browser game in `index.html`
- PWA manifest and app icon
- Service worker for basic offline caching
- GitHub Actions workflow to publish to GitHub Pages

## Publish
The workflow in `.github/workflows/pages.yml` deploys on pushes to `main`. In GitHub, open **Settings → Pages** and set the source to **GitHub Actions** if it is not already selected. Check the **Actions** tab for deployment status.

## Current scope and limitations
This is a 2D browser prototype, not yet a production 3D remake. It uses local device storage and does not include online accounts, cloud saves, live friend leaderboards, multiplayer, or a signed Android APK/AAB. See [ANDROID-NEXT-STEPS.md](ANDROID-NEXT-STEPS.md) for the Android packaging path.
