
# MSRA Tracker

![CI](https://github.com/USER/msra-tracker/actions/workflows/android-ci.yml/badge.svg)
![Release](https://github.com/USER/msra-tracker/actions/workflows/android-release.yml/badge.svg)

MSRA study planner app (Compose + Room).

## Features
- 16-week study grid with progress tracking
- Daily planner with Pomodoro & Qs
- Flashcard tracker
- Mock scores log
- GMC principles & SJT playbook screens
- Exam fortnight checklist
- Offline-first (Room DB)

## CI/CD
- ✅ Debug APK on every push/PR
- 🌙 Nightly builds (2 AM)
- 🚀 Release APK + AAB on tags
- ☁️ GitHub Release with changelog
- ▶️ Optional Play Store upload
- 🔒 Keystore secrets in GitHub Secrets

## How to Release
1. Tag a version:
   ```bash
   git tag v1.2.3
   git push --tags
   ```
2. GitHub Actions builds signed APK + AAB, creates a Release, uploads artifacts.
3. (Optional) If Play Store secrets are set, AAB is uploaded automatically.

## Secrets Required
- ANDROID_KEYSTORE_BASE64
- ANDROID_KEY_ALIAS
- ANDROID_KEY_PASSWORD
- ANDROID_KEYSTORE_PASSWORD
- (Optional) PLAY_STORE_JSON, PLAY_PACKAGE_NAME, PLAY_TRACK
- (Optional) CODECOV_TOKEN for coverage

---
