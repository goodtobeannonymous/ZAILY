# Zaily

**Your everyday digital toolkit — simple, useful, and designed to work offline.**

Zaily is an all-in-one utility and productivity app designed to bring everyday tools into one organized place. It combines notes, tasks, lists, money management, document storage, PDF and image utilities, scanning, and student-focused coding tools in a single experience.

The app is designed with a clean, responsive interface for phones and tablets, with a focus on practical workflows, accessibility, and offline availability.

> **Project status:** Update this document before publishing a public release. Replace every `TODO` item with verified project information.

## Highlights

- **Notes** — create and organize notes, with an editor designed for comfortable everyday writing.
- **Tasks** — keep track of to-dos and personal work.
- **Lists** — organize shopping lists, checklists, and other collections.
- **Money Manager** — record and review personal income and expenses.
- **Document Vault** — keep supported documents organized in one place.
- **PDF & Image Tools** — access supported document and image utilities.
- **Scanner** — use supported scanning features to digitize documents.
- **Student Coding Labs** — access learning-oriented coding tools.
- **Senior-Friendly Mode** — a simplified experience intended to make supported features easier to use.
- **AI capability** — selected AI-powered features may require an internet connection and server-side Gemini API access.

Feature availability can vary by release, device, Android version, and subscription plan. Check the in-app feature list for the current availability of each tool.

## Design goals

- One consistent Zaily visual identity across the app.
- Responsive layouts for different phone and tablet screen sizes.
- Clear controls, readable text, and consistent iconography.
- Useful offline access wherever a feature does not require a remote service.
- Predictable saving behavior and clear feedback for user actions.
- A lightweight, practical experience rather than an unnecessary social feed.

## Offline and online behavior

Zaily is designed as an **offline-first utility app**, not as a promise that every feature works without a connection.

- Core tools that process data locally can work offline.
- Features that use a remote AI service, account service, cloud synchronization, email delivery, or other server-side capability need an internet connection.
- AI-powered functionality uses server-side Gemini API capability where enabled.
- Some features may also depend on Android permissions or supported device hardware.

The app should clearly identify features that require connectivity. Confirm the behavior of each feature on the release build before publishing.

## Compatibility

- **Platform:** Android
- **Minimum Android version:** TODO — confirm from the app's `minSdk`.
- **Target Android version:** TODO — confirm from the app's `targetSdk`.
- **Supported form factors:** Phones and tablets; verify the release on representative screen sizes.
- **Architecture / technology:** TODO — add the actual languages, frameworks, and build system.

Do not publish a specific Android compatibility claim until it has been checked against the final APK/AAB and tested devices.

## Installation

### Install from a release

1. Open the project's official release page: TODO — add release URL.
2. Download the APK that matches the release and device.
3. If Android asks, allow installation from the source used to download the APK.
4. Install and open Zaily.
5. Review requested permissions and grant only those needed for the features you use.

Only install builds from a trusted, official Zaily distribution channel.

### Build from source

The exact build steps depend on the current repository configuration.

1. Install the required version of Android Studio and the JDK specified by the project.
2. Clone this repository.
3. Open the project in Android Studio.
4. Allow Gradle synchronization to complete.
5. Build and test the app using the project's configured build variant.

TODO: Add the verified clone URL, JDK version, Gradle version, Android Gradle Plugin version, and exact build command.

## Privacy and data

Zaily may process information that users enter into its tools, such as notes, tasks, lists, financial records, and documents.

Before release, document accurately:
- Which information stays only on the device.
- Which information is sent to Zaily servers.
- Which features communicate with third-party services, including Gemini.
- Whether accounts, analytics, crash reporting, backups, or synchronization are enabled.
- How users can request account or data deletion, if applicable.

See [PRIVACY.md](PRIVACY.md). This file is a documentation checklist, not a substitute for a verified privacy policy.

## Subscriptions and plans

If a release includes Free, paid, or subscription-based plans, the app must show the current price, billing period, included features, renewal terms, and cancellation instructions before purchase.

Plan entitlements must be checked against the active subscription state. Do not rely on the plan name alone to determine feature access.

TODO: Add the verified plan names, prices, billing provider, and subscription-management URL.

## Support

- Website: https://zaily.gt.tc/
- Support email: TODO — add a monitored support email.
- Issue tracker: TODO — add the public issue-reporting URL.

When reporting a problem, include the app version, Android version, device model, steps to reproduce, and a screenshot or screen recording when safe to share. Do not include passwords, private notes, financial details, or sensitive documents.

## License

TODO: Choose and add the correct license before publishing source code. If the project is not open source, state that clearly and do not imply that users may reuse the source.

## Release checklist

Before publishing a release:

- [ ] Confirm version name and version code.
- [ ] Build the release APK/AAB from the intended commit.
- [ ] Verify signing and retain signing-key backups securely.
- [ ] Test installation, upgrade, and launch.
- [ ] Test core features in airplane mode and online.
- [ ] Verify AI/server-dependent features and their error states.
- [ ] Test phone and tablet layouts, including narrow screens.
- [ ] Check dark and light themes.
- [ ] Check save, reload, app restart, and data-retention behavior.
- [ ] Verify subscription entitlements and purchase disclosures, if applicable.
- [ ] Review permissions and privacy disclosures.
- [ ] Publish release notes and update the changelog.
