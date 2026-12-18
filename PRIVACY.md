# Privacy and Data Handling — Release Checklist

> This document is a preparation checklist. It is not a verified privacy policy and must not be published as a definitive statement until every item has been checked against the app, backend, and third-party services.

## Data categories to review

Identify whether Zaily collects, stores, transmits, or shares any of the following:

- Account identifiers and contact details.
- Notes, tasks, lists, and other user-created content.
- Financial entries stored in Money Manager.
- Documents, images, and scanned files.
- Device information, diagnostics, and crash reports.
- Subscription and purchase status.
- AI prompts, uploaded content, and AI-generated responses.

## Storage and processing

For each feature, document:
1. Whether data is stored on the device.
2. Whether data is uploaded to a Zaily server.
3. Whether data is sent to a third-party provider.
4. How long data is retained.
5. How users can export or delete it.
6. Whether data is encrypted in transit and at rest.

## AI and third-party services

If an AI feature uses Gemini through a Zaily server:
- Explain that the feature requires an internet connection.
- Explain what user input is sent for processing.
- Identify the service provider in the formal privacy policy where required.
- State the applicable retention and processing practices accurately.
- Never claim that AI requests remain only on-device if they are sent to a server.

## Android permissions

List only permissions used by the shipped build and explain their purpose. Potential examples to verify include:
- Camera — only if required by scanning or capture features.
- Photos/media or file access — only if required to select or save user files.
- Notifications — only if the app sends notifications.

Permission names and behavior depend on the implementation and Android version.

## Required pre-release checks

- [ ] Inspect Android manifest permissions.
- [ ] Inspect SDKs and third-party dependencies.
- [ ] Inspect network requests made by the app.
- [ ] Inspect backend logs and retention configuration.
- [ ] Confirm account deletion and data deletion behavior.
- [ ] Confirm whether analytics or crash reporting is enabled.
- [ ] Confirm AI provider data handling.
- [ ] Complete the relevant app-store data safety forms.
- [ ] Publish a real privacy policy at a stable public URL.
- [ ] Add the privacy policy URL to the app and store listing.

## Privacy policy URL

TODO — add the final, publicly accessible privacy policy URL.
