# Flugblatt Vergleich – APK erzeugen

Ordner `www/` = die App (index.html, Service Worker, Manifest, Icons).

## Weg A: Ohne Installation (GitHub, kostenlos)
1. Auf github.com ein neues Repository anlegen und den gesamten Ordnerinhalt hochladen
   (inkl. des versteckten Ordners `.github`).
2. Reiter **Actions** → „APK bauen" → **Run workflow**.
3. Nach ca. 5 Min. unter dem fertigen Lauf bei **Artifacts** `flugblatt-apk` herunterladen,
   entpacken, `app-debug.apk` aufs Handy kopieren und installieren
   (Einstellung „Installation aus unbekannten Quellen" erlauben).

## Weg B: Lokal (Node 20, JDK 17, Android Studio/SDK nötig)
    npm install
    npx cap add android
    npx cap sync android
    cd android && ./gradlew assembleDebug
APK: `android/app/build/outputs/apk/debug/app-debug.apk`

## Weg C: PWABuilder (pwabuilder.com)
Nur möglich, wenn `www/` per HTTPS gehostet ist (z. B. GitHub Pages).

## Hinweise
- Die Debug-APK ist zum Eigengebrauch gedacht. Für den Play Store braucht es eine signierte Release-Version (AAB).
- Preise pflegst du in `www/index.html` (Array `offers`) und `STAND`; danach neu bauen.
