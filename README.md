# Narco Wars: 2027 Next-Gen Edition (v3.1.0)

Retro-futuristic NYC trading & territory strategy game built as a cross-platform **Progressive Web App (PWA)** for **Android**, **iPhone**, and **Desktop** browsers.

## Preview

| Desktop View | Mobile View (Android & iPhone) |
| :---: | :---: |
| ![Narco Wars Desktop View](screenshot-desktop.png) | ![Narco Wars Mobile View](screenshot-mobile.png) |

## Play on Mobile (Android & iPhone)

**Live Game URL (once GitHub Pages is enabled):** https://seanworks925.github.io/Narco-Wars/

### Install on Android (Chrome PWA)
1. Open **https://seanworks925.github.io/Narco-Wars/** in **Chrome** on Android.
2. Tap the **Install** prompt (or tap the **3-dot menu (`⋮`) -> Install app / Add to Home screen**).
3. Launch **Narco Wars** from your app drawer or Home screen as a standalone PWA (offline shell powered by [sw.js](sw.js) + [manifest.webmanifest](manifest.webmanifest)).

### Install on iPhone (Safari)
1. Open **https://seanworks925.github.io/Narco-Wars/** in **Safari** on your iPhone (or point your Camera app at the QR code below).
2. Tap the **Share** button (square with an up arrow).
3. Scroll down and tap **Add to Home Screen** -> **Add**.
4. Launch **Narco Wars** from your Home Screen like a full-screen app.

![Scan with Phone Camera to open Live Game](qr-play.png)

> **Why would `github.io` return 404?** GitHub Pages must be turned on once in the repository settings: open **[Pages Settings](https://github.com/seanworks925/Narco-Wars/settings/pages)** -> **Build and deployment -> Source** -> choose **Deploy from a branch** -> **`main`** + **`/ (root)`** -> click **Save**, then wait ~1–2 minutes for `https://seanworks925.github.io/Narco-Wars/` to go live.

## Touch & Gameplay Features
- **Cross-Platform Mobile PWA**: Standalone install support for Android Chrome (`sw.js` + `manifest.webmanifest`) and iPhone Safari (`apple-touch-icon.png`), notch/home-bar safe-area padding, swipe gestures on the street canvas (swipe left for **Burner Phone**, swipe right for **Turf & Crew**), and native Share Sheet support for Score Cards.
- **Holidays, Weather & Street Parties**: Live cycles for **Christmas (Santa & Reindeer Sleigh)**, **Thanksgiving (Strutting NYC Turkey)**, **Snow**, **Rain**, **Arctic Blizzard**, **Day Block Parties**, and **Night Street Raves** — toggleable anytime right above the dispatch log.
- **Tony's 24/7 NYC Pizza Parlor**: Grab slices, Garlic Knots, or a Party Pie via the Pizza Parlor button (or by tapping the parlor right on the street canvas) to heal HP and cool NYPD Heat.
- **3D Perspective Canvas & 8 Locations**: Real-time 3D extruded buildings, vanishing-point sidewalks/curbs, rotating 3D skyline hologram, interactive camera tilt (`View: 3D` toggle), and 8 destinations (`Bronx`, `Ghetto`, `Central Park`, `Manhattan`, `Coney Island`, `Brooklyn`, `Jersey City`, `Newark NJ`) with custom landmarks.
- **Transit & Rideshare (Always Available)**: Travel via `MTA ($0)`, `Cab ($150)`, `Tesla Cybercab ($180)`, `Lyft ($225)`, `Google Waymo ($260)`, or `Uber ($325)` — with autonomous Cybercabs & Waymos cruising the street traffic continuously and offering heat cooling + mugging protection.
- **Turf, Crew & Burner Phone**: Purchase borough fronts for daily passive income and safe houses, recruit crew (`Cipher` & `Tank`), equip sprite cosmetics (`Holo-Visor & Gold Chain`, `Chrome Cyber-Trenchcoat`), and ping Darknet tips or cool NYPD heat via the Encrypted Burner Phone.
- **Logistics (Smuggling), Reputation & Contacts**: Ship stash across NYC/NJ into regional Safe Houses (`Logistics`), build **Reputation** (`Nobody -> Kingpin`) for better buy/sell margins & credit caps, react to multi-day **World Events**, and run delivery contracts for 4 characterized **Contacts** (`Vex`, `Mami Elena`, `Kairo`, `Sgt. "Bones" Miller`).
- **Dynamic Borough & Subway Audio**: Procedural Web Audio synth shifts by location (gritty low bass in `Bronx`, faster neon pulses in `Manhattan`, constant industrial hum on the `Subway`, plus custom moods for every region).
- **Daily Seed & Built-In QA Suite**: Toggle deterministic Daily Challenge seeds (`SEED-YYYY-MM-DD`) and run the built-in 6-suite QA & 100-run Monte Carlo bot simulator right inside the app.

## Running Locally
Open [index.html](index.html) via any static web server (for example `python -m http.server 8765`).

## License
Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 seanworks925.
