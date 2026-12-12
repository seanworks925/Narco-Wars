# Narco Wars: 2027 Next-Gen Edition (v3.1.0)

Retro-futuristic NYC trading & territory strategy game built with HTML5 Canvas and Tailwind CSS.

## Play on Mobile (Android & iPhone)

**Live Game URL (once GitHub Pages is enabled):** https://seanworks925.github.io/Narco-Wars/

### Install on Android (Chrome PWA)
1. Open **https://seanworks925.github.io/Narco-Wars/** in **Chrome** on Android.
2. Tap the **Install** banner (or tap the **3-dot menu (`⋮`) -> Install app / Add to Home screen**).
3. Launch **Narco Wars** from your app drawer/Home screen as a standalone PWA (offline shell powered by `sw.js` + `manifest.webmanifest`).

### Install on iPhone (Safari)
1. Open **https://seanworks925.github.io/Narco-Wars/** in **Safari** on your iPhone (or point your Camera app at the QR code below).
2. Tap the **Share** button (square with an up arrow).
3. Scroll down and tap **Add to Home Screen** -> **Add**.
4. Launch **Narco Wars** from your Home Screen like a full-screen app.

![Scan with Phone Camera to open Live Game](qr-play.png)

> **Repo Owner Setup (Required Once for the `github.io` Link):** On your repository page, click **Settings -> Pages**, under **Build and deployment -> Source** select **Deploy from a branch**, pick **`main`** + **`/ (root)`**, and click **Save**. Wait ~1–2 minutes for `https://seanworks925.github.io/Narco-Wars/` to go live.

## Touch & Gameplay Features
- **iPhone Safari Ergonomics**: Full-screen Home Screen manifest (`manifest.webmanifest`), custom app icon (`apple-touch-icon.png`), notch/home-bar safe-area padding, swipe gestures on the street canvas (swipe left for **Burner Phone**, swipe right for **Turf & Crew**), and native iOS Share Sheet support for Score Cards.
- **Dynamic 2D NYC Canvas**: Six distinct boroughs (`Bronx`, `Ghetto`, `Central Park`, `Manhattan`, `Coney Island`, `Brooklyn`) with custom landmarks, weather cycles, skyline drones, street steam, and animations.
- **Transit & Rideshare**: Travel via `MTA ($0)`, `Cab ($150)`, `Lyft ($225)`, or `Uber ($325)` with differing cop encounter modifiers, mugging protection, and heat cooling.
- **Turf, Crew & Burner Phone**: Purchase borough fronts for daily passive income and safe houses, recruit crew (`Cipher` & `Tank`), equip sprite cosmetics (`Holo-Visor & Gold Chain`, `Chrome Cyber-Trenchcoat`), and ping Darknet tips or cool NYPD heat via the Encrypted Burner Phone.
- **Daily Seed & Built-In QA Suite**: Toggle deterministic Daily Challenge seeds (`SEED-YYYY-MM-DD`) and run the built-in 6-suite QA & 100-run Monte Carlo bot simulator right inside the app.

## Running Locally
Open [index.html](index.html) via any static web server (for example `python -m http.server 8765`).

## License
Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 seanworks925.
