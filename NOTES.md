# QC Minivan Owners: project notes

Source of truth for decisions. Update on every change.

## Basics
- Repo: gnotesamsung7-hue/qc-minivan-owners (public). Capacitor 6 app; the web app is `www/index.html` (single file) + `www/config.js`.
- Package id: `com.qcminivanowners.app` (changed from `com.sabay.groupradio` when renamed; that needed one uninstall).
- Version: `const VERSION` in `www/index.html`, shown on the start screen. Current: 1.8.1.
- Backend: Firebase project `qc-minivan-owners` (Spark plan), Realtime Database in Singapore, Anonymous sign-in. Rules: `database.rules.json` (paste into the console and Publish after every change).
- Never asks for a real name: callsigns only.

## Build
- Workflow: `.github/workflows/main.yml` (copy of `build.yml` from Claude's deliveries). Builds on push to main, publishes the APK to Releases as `QC-Minivan-Owners.apk`.
- QR / invite card link: `https://github.com/gnotesamsung7-hue/qc-minivan-owners/releases/latest/download/QC-Minivan-Owners.apk`. Keep that asset name; printed invite cards depend on it.
- Signing: fixed debug keystore from secret `DEBUG_KEYSTORE_B64`. Without the secret every build gets a random key and cannot update over an existing install. Keep a backup of the keystore text outside GitHub.
- The workflow must copy `@capacitor/core/dist/capacitor.js` into `www/lib/`; without it the native plugins (background location, notifications, text-to-speech, native HTTP) silently fall back to web mode.

## Features by phase
1. Route planner (draw + GPX), live map, push-to-talk (Opus via Firebase).
2. QR invite with install steps, join notice, location pause, delete on leave, VOX hands-free.
3. Tile cache, battery saver, pixel avatar maker, 18 colors, callsign ideas, Me tab.
4. Background location (foreground service), proximity alerts (sound/voice, rings, convoy jingle), new navy/teal look, splash.
5. Minimizable chat, fuel tracker (FillUp+ features), van photo markers.
6. Directions (OSRM route, Nominatim search, Google Maps/Waze hand-off, shared convoy destination), HUD windshield mirror mode, sound library, voice settings.
7. Character voice styles, meme sound effects, record own voice pack and sounds.
8. Retro RPG map style (CARTO voyager_nolabels repainted as pixel tiles), version on start screen.
9. Organizer can remove members (1.8.1). Whoever taps "Start a new group" is saved as `meta/owner`; the organizer gets Remove in the Team list. Remove writes `kicked/<uid>` and deletes that member's `members/` and `pics/` entries. The removed phone sees a notice and leaves. Rules stop removed members reading or writing anything in the group and block rejoining with the code. Groups made before 1.8.1 have no organizer, so start a new group to use this. The organizer role belongs to the phone (anonymous sign-in), so reinstalling the app loses it. No "undo remove" button yet; the organizer would need to delete `kicked/<uid>` in the Firebase console.

## Known limits
- Routes have no live traffic; Google Maps/Waze buttons cover that.
- No true push when the app is fully closed (needs Firebase Blaze + Cloud Functions; offered, not chosen).
- Recorded clips and sound effects play only while the app is on screen; TTS works in background.

## Housekeeping
- Repo root has stray `index.html` and `build-apk.yml` from Suntukan sa Kanto (uploaded here by mistake, Nov 17). Safe to delete; not used by this build.
