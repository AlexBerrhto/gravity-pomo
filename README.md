# Gravity Pomo — Build Guide

Tilt your phone to start focus/break timers. Upright = pause.

---

## Project structure

```
gravity-pomo/
├── www/
│   └── index.html          ← the entire app lives here
├── capacitor.config.json   ← Capacitor settings (app ID, name)
├── package.json
├── CHANGELOG.md            ← version history
└── .gitignore
```

---

## Prerequisites (install once)

| Tool | Download |
|------|----------|
| Node.js 18+ | https://nodejs.org |
| Android Studio | https://developer.android.com/studio |
| Java JDK 17 | bundled with Android Studio |

After installing Android Studio, open it once and let it install the Android SDK.

---

## Step 1 — Set up the project

```bash
# Clone your repo (after pushing to GitHub)
git clone https://github.com/YOUR_USERNAME/gravity-pomo.git
cd gravity-pomo

# Install Capacitor
npm install

# Add the Android platform (only needed once)
npx cap add android
```

---

## Step 2 — Build the APK

```bash
# Sync your www/ files into the Android project
npx cap sync android

# Option A: Build debug APK directly (no Android Studio needed)
cd android
./gradlew assembleDebug

# The APK will be at:
# android/app/build/outputs/apk/debug/app-debug.apk
```

**Option B — Open in Android Studio** (visual, easier for beginners):
```bash
npx cap open android
```
Then in Android Studio: **Build → Build Bundle(s) / APK(s) → Build APK(s)**

---

## Step 3 — Install on your phone

**Via USB:**
```bash
# Enable Developer Options + USB Debugging on your phone
# Then:
adb install android/app/build/outputs/apk/debug/app-debug.apk
```

**Via file transfer:**
1. Copy `app-debug.apk` to your phone
2. Open it in the Files app → tap Install
3. Allow "Install from unknown sources" if prompted

---

## Version control with Git

```bash
# First time setup
git init
git add .
git commit -m "v1.0.0: initial release"

# Push to GitHub
git remote add origin https://github.com/YOUR_USERNAME/gravity-pomo.git
git push -u origin main
```

**Every time you update the app:**
```bash
# 1. Edit www/index.html
# 2. Update the version in index.html (<div class="version-tag">v1.x.x</div>)
# 3. Update CHANGELOG.md
# 4. Commit with a version tag

git add .
git commit -m "v1.1.0: add sound effects"
git tag v1.1.0
git push && git push --tags

# 5. Rebuild APK
npx cap sync android
cd android && ./gradlew assembleDebug
```

**Versioning convention:**
- `v1.0.0` → first working release
- `v1.0.1` → bug fix (no new features)
- `v1.1.0` → new feature added
- `v2.0.0` → major redesign or breaking change

---

## Releasing a signed APK (for sharing / Play Store)

A debug APK works fine for personal use. For sharing with others, create a signed release build:

```bash
# Generate a keystore (one time)
keytool -genkey -v -keystore gravity-pomo.keystore \
  -alias gravity-pomo -keyalg RSA -keysize 2048 -validity 10000

# Build release APK
cd android
./gradlew assembleRelease

# Sign it
apksigner sign --ks ../gravity-pomo.keystore \
  --out app-release-signed.apk \
  app/build/outputs/apk/release/app-release-unsigned.apk
```

Keep `gravity-pomo.keystore` safe — you need the same file for every update.

---

## Suggested next features

- [ ] Sound/chime on timer complete
- [ ] Notification when timer ends (even if app is backgrounded)
- [ ] Statistics screen (total focus time today)
- [ ] Custom tilt threshold presets
- [ ] Dark/light theme toggle
