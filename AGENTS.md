# Project Instructions: Marshmallow Planet

## 1. Instruction Precedence & Global Boundaries

This repository follows the 6-level instruction precedence order:
1. System and tool safety policy
2. User's explicit request
3. **Project-local instructions in this repository (authoritative over global skills)**
4. Approved task-specific requirements
5. Shared global skills (`~/skills/shared/` and `~/.agents/skills/` if present on the developer machine)
6. Tool defaults

**Boundary Rule:** Shared global skills are advisory and optional. Project builds, tests, and runtime code must never depend on `~/skills` being installed. Never write project-specific details, secrets, or credentials into `~/skills`.

## 2. Project Overview & Architecture

- **Purpose:** 7-world, kid-friendly (ages 6–8) arcade kart side-scroller built with a dad and his 6-year-old son, packaged as an offline Android WebView app and installable PWA.
- **Stack:** Vanilla HTML5 Canvas / CSS / Web Audio API (zero external CDNs, zero trackers, zero permissions), Android Gradle wrapper (`compileSdk/targetSdk 35`, `minSdk 24`, Java 17), GitHub Pages for static PWA + privacy policy hosting.
- **Key files & directories:**
  - `index.html`, `manifest.json`, `sw.js`, `icons/`: Offline playable PWA (served directly by GitHub Pages)
  - `privacy-policy.html`: Public COPPA / Google Play Families-compliant privacy policy
  - `android/`: Offline WebView wrapper (`com.marshmallowplanet.racer`, zero permissions)
  - `store-assets/`: Play Store `512×512` icon, `1024×500` feature graphic, and `1280×720` screenshots

## 3. Build, Test & Verification Commands

- **Copy web updates into Android assets:** `cp index.html android/app/src/main/assets/index.html`
- **Build Debug APK:** `cd android && gradle --no-daemon assembleDebug`
- **Build Signed Release AAB:** `cd android && gradle --no-daemon bundleRelease` *(requires local `upload-keystore.jks` + `keystore.properties` — never commit)*
- **Verify AAB signature:** `jarsigner -verify android/app/build/outputs/bundle/release/app-release.aab`
- **Verify zero permissions:** `aapt dump permissions android/app/build/outputs/apk/debug/app-debug.apk`

## 4. Project-Specific Conventions & Constraints

- **Gameplay rules (approved by co-creators):**
  - 4 selectable, customizable karts (`Turbo Buggy`, `Rocket Racer`, `Monster Buggy`, `Lunar Rover`), swappable anytime (`C` / Garage).
  - Bigger jump + **Hold Jump = Rocket Boost float** with fuel bar that refills on landing.
  - **No floating coins on the track:** strictly **+10 coins** at halfway and **+20 coins** at the finish (`30`/planet, `210` total).
  - **Green cannons with yellow rims** stay quiet until jumped over, then blast fast shots beneath the kart.
  - **Checkered floor only** at the finish line — **no archway** — preceded by a big Final Rush gauntlet.
  - **7 Planets:** Marshmallow Planet → Bubblegum Nebula → Slime Jungle → **Red Mirage** (full crimson tint over everything including cars) → Crystal Comet → Turbo Thunder → **Lava Planet** (finale).
- **Google Play Families / Privacy:** Zero network permissions, zero external HTTP requests/CDNs, zero ads/analytics/IAP. Keep `privacy-policy.html` live and accurate.
- **Security:** Never commit `*.jks`, `*.keystore`, `keystore.properties`, `local.properties`, or secrets.

## 5. Applicable Shared Skills (Optional Advisory Pointers)

- `global-to-project-boundaries` (6-level precedence & read-only global library rules)
- `idea-to-ticket` / `implement-ticket` (optional for future feature epics)
