# Lily's Play Game (app version)

This folder is the game as an installable app. It gets its own icon on the home screen, opens full screen, and still works with no internet once it has been opened one time.

## 1. Put it online (one time)

The app needs a web address once so a tablet can install it. Either way below is free.

- **GitHub Pages:** put these files in a GitHub repository, then turn on Settings > Pages > "Deploy from a branch" (main, root folder). The address looks like `https://<your-username>.github.io/lilys-play-game/`.
- **Netlify Drop:** sign in at https://app.netlify.com/drop and drag this whole folder onto the page. It gives you an address right away. Sign in first, because a drop made without an account is deleted after about an hour.

Anyone who has the address can open the game.

## 2. Install it on the tablet or phone

- **iPad / iPhone (Safari):** open the address, tap the Share button, then tap **Add to Home Screen**.
- **Android (Chrome):** open the address, tap the ⋮ menu, then tap **Install app** or **Add to Home screen**.

Open the new icon once while you're online. After that it works anywhere, even in the car.

## Updating the game later

Change `index.html`, then bump `VERSION` in `sw.js` (for example `lily-v2`) and upload again. The tablet picks up the new version the next time the app opens online.

Font: Baloo 2 (SIL Open Font License).
