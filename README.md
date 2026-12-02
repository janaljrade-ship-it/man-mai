# كاشف اليمن — Yemen Number Finder

Starter project for a bilingual-ready Flutter app targeting Android and iOS.

## Current status
- Arabic right-to-left starter interface.
- Phone-number input and basic Yemen-format validation.
- Search against clearly labeled demo-only records.
- No real personal phone-number database, caller-ID permissions, or network lookup is included.

## Run locally
1. Install Flutter SDK and Android Studio / Xcode (Xcode is required to build for iOS).
2. In this folder run: `flutter pub get`
3. Run on a connected emulator/device: `flutter run`

## Important product and privacy decisions
- Do not scrape, buy, or publish private subscriber lists.
- Populate a real directory only from lawful, documented sources with an appropriate basis/consent, correction and removal process, and abuse reporting.
- Treat user-submitted names and spam reports as unverified until moderated.
- Android caller identification requires a native CallScreeningService integration and the user's explicit role/permission selection.
- iOS caller identification uses a Call Directory extension and has platform-specific constraints; it is not equivalent to Android real-time call screening.
- The app currently performs no caller-ID detection and does not request contacts, call-log, or phone permissions.

## Next milestones
1. Confirm app name, branding, and minimum supported Android/iOS versions.
2. Design the database and moderation workflow.
3. Add backend/API and secure search.
4. Add account, report, and correction flows.
5. Implement and test platform-specific caller-ID extensions.
6. Prepare store privacy disclosures and release builds.
