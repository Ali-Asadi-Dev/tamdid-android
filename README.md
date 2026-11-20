# Tamdid for Android · تمدید

**A free, open-source subscription tracker.** See what you pay for, what it costs per month and what renews next, with a reminder before every renewal and every free trial that's about to turn into a payment.

[![Android](https://github.com/Ali-Asadi-Dev/tamdid-android/actions/workflows/android.yml/badge.svg)](https://github.com/Ali-Asadi-Dev/tamdid-android/actions/workflows/android.yml)

No account, no ads, no tracking. English, Persian, Arabic, Turkish and German, with right-to-left layouts, native digits, the Solar Hijri (Jalali) calendar and the Iranian toman. Built for [Cafe Bazaar](https://cafebazaar.ir) and Google Play.

The iOS version is a separate repository: **[Ali-Asadi-Dev/tamdid-IOS](https://github.com/Ali-Asadi-Dev/tamdid-IOS)** (SwiftUI).

<p>
  <img src="docs/screenshots/android-en-home.png" width="200" alt="Home: monthly total, upcoming renewals, ending trials">
  <img src="docs/screenshots/android-en-calendar.png" width="200" alt="Calendar with renewal markers">
  <img src="docs/screenshots/android-fa-home.png" width="200" alt="Home in Persian, right to left, in tomans">
  <img src="docs/screenshots/android-ar-home.png" width="200" alt="Home in Arabic">
</p>

## Stack

Kotlin · Jetpack Compose · Material 3 · type-safe Navigation · `StateFlow` + one ViewModel per screen · kotlinx.serialization · AlarmManager reminders · Robolectric UI tests.

| Module | What it contains |
|---|---|
| `core` | Pure Kotlin/JVM business rules: renewal dates, money, Jalali calendar, insights, reminder planning, JSON storage, CSV export |
| `app` | Compose UI, repository, reminders, per-app language picker |

## Shared with iOS

The two apps share **rules, not code**. `shared/test-vectors/business-rules.json` holds fixtures that both this repo's tests and the iOS tests run (renewal dates, Jalali conversion, money formatting and parsing in five languages), and `shared/i18n/translations.json` holds the UI text for both. Keep these files identical in both repositories.

## Build and test

```bash
./gradlew :core:test :app:testDebugUnitTest :app:lintDebug
./gradlew :app:installDebug
python3 tools/i18n.py          # regenerate strings after editing shared/i18n/translations.json
```

UI tests save screenshots of every screen in every language to `app/build/screenshots`.

## Release (Cafe Bazaar)

1. Create a release keystore once and **back it up**: a lost key means the app can never be updated.
   ```bash
   keytool -genkeypair -v -keystore tamdid-release.jks -keyalg RSA -keysize 4096 -validity 10000 -alias tamdid
   ```
2. Create `keystore.properties` (git-ignored) next to `settings.gradle.kts`:
   ```properties
   storeFile=tamdid-release.jks
   storePassword=…
   keyAlias=tamdid
   keyPassword=…
   ```
3. `./gradlew :app:assembleRelease` → `app/build/outputs/apk/release/app-release.apk`.

The package name `com.aliasadi.tamdid` is permanent once published.

## License

MIT
