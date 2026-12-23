# SafeCity Navigator — Android app project

This is a separate Capacitor Android-app project made from the supplied SafeCity Navigator website.

## Important: original website preserved

The original `index.html`, `css/style.css`, and `js/script.js` are copied into `www/` without intentional edits. This project displays that same web application inside an Android WebView, so the existing layout, map, route algorithms, and controls remain the source of truth. The original ZIP/project is not modified.

## Requirements on Windows

1. Install Node.js LTS.
2. Install Android Studio and its Android SDK.
3. Open PowerShell in this folder.
4. Run:

```powershell
npm install
npx cap add android
npx cap sync android
npx cap open android
```

5. In Android Studio, wait for Gradle sync, select an emulator or connect an Android phone with USB debugging enabled, then press **Run**.

To create a debug APK from Android Studio, use **Build > Build Bundle(s) / APK(s) > Build APK(s)**. Android Studio will show the output location.

## After editing the web files

If you later make changes inside `www/`, run:

```powershell
npx cap sync android
```

## Scope and limitations

- This packages the current browser-based project as an installable Android app; it does not turn the current simulated SOS into a real emergency service.
- Existing sample city data and simulated time/crowd/safety information remain as they are.
- GPS, live safety feeds, push notifications, and genuine emergency-service integration are not added by this packaging step.
- The `java-original/` folder is retained in the parent original project, but the current browser interface executes the JavaScript in `www/js/script.js`.

## Project layout

- `www/` — copied website assets used by the Android app.
- `package.json` — Capacitor dependencies and commands.
- `capacitor.config.json` — Android app identity and web asset configuration.
