# VetNestly App 🐾

Premium pet-care app for [vetnestly.org](https://www.vetnestly.org/) — *Care with Love. Protect with Compassion.*

Built as a fast PWA + Capacitor project, so the same code runs in the browser, installs as an app, and builds a real Android APK/AAB. No paid tools required.

## Features
- Splash screen with VetNestly branding
- Home with search + dog/cat care guides (live vetnestly.org articles)
- Food Safety Checker (dog/cat safe · caution · danger)
- My Pet profile (saved on device)
- Reminders (vaccine, flea treatment, vet visits — saved on device)
- Dark mode, offline support (service worker), installable PWA
- English UI, VetNestly green premium design

## Run locally
```bash
npm start          # serves www/
# or open www/index.html in a browser
```

## Build Android APK (free, via GitHub)
1. Push this folder to GitHub (steps below).
2. GitHub → **Actions** tab → **Build Android APK** runs automatically.
3. Download the `vetnestly-debug-apk` artifact — install on any Android phone.

Local Android build (needs Android Studio):
```bash
npm install
npx cap add android
npx cap sync android
npx cap open android   # build APK/AAB in Android Studio
```

## Push to GitHub
Create an empty repo named `vetnestly-app` on github.com, then:
```bash
cd vetnestly-app
git add .
git commit -m "VetNestly app v1"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/vetnestly-app.git
git push -u origin main
```

## Notes
- App ID: `org.vetnestly.app`
- VetNestly is a pet-care publication, not a veterinarian or clinic. Content is education only; emergencies need a vet.
- Publisher/editor: MD Solaiman Ali Pramanik.
