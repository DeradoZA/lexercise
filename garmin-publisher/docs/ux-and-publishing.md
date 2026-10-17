# UX and Publishing

## Wearable UX principles

Garmin's UX guidance emphasizes product context and quick observation: show the information that matters promptly, minimize interaction, and fit the app to the device's primary use. A cycling computer should not compromise a ride; an outdoor tool should not assume a network; a watch interaction should not require phone-sized attention.

Before polishing screens, decide which Garmin product families and app type the experience serves. A layout that works on one round watch may not fit a rectangular display, monochrome screen, or different input model.

## Privacy and permissions

Request only needed permissions and explain data use clearly. If the app collects personal data, Garmin's developer agreement and applicable law may require a privacy policy, consent, data retention limits, and deletion handling. Treat location and health-related information with particular care. This page is an engineering checklist, not legal advice; review current Garmin requirements and applicable law for the actual app.

## Release checklist

- [ ] Manifest app type, entry class, API floor, products, permissions, and dependencies are intentional.
- [ ] Build and runtime behavior checked on the products being declared.
- [ ] Strings, screenshots, launcher icon, and store description match the shipped app.
- [ ] Offline, denied-permission, no-sensor, and reconnect behavior are understandable.
- [ ] No diagnostic secrets, test credentials, or debug-only behavior are present.
- [ ] Privacy policy and data disclosures are accurate if data is collected.
- [ ] Export the `.iq` package with **Monkey C: Export Project** and retain the tested artifact.
- [ ] Submit through Garmin's developer portal and address any review feedback.

The reviewed publishing page describes a product check, `.iq` export, upload, store metadata, and review. Timelines and dashboard steps can change, so don't treat old review-time estimates as guarantees.

## Beta, trials, and review requests

**Beta apps** stage an app for production-like testing of settings and Garmin Connect integration without releasing the production listing. Garmin documents using an alternate manifest app ID; the beta has its own store identity and remains private to the developer account. Keep beta and production IDs/artifacts distinct, then export the production ID intentionally when releasing.

**Trial mode** is enabled in the manifest and can expose limited or time-based behavior. `AppBase.isTrial()` identifies trial execution; a time-based trial can report remaining days through the trial hook. Trial support is not available for watch faces. A custom unlock endpoint has server-side requirements and must use HTTPS; the store unlock callback uses signed OAuth 1.0. Treat this as a backend/payment workflow and re-check the current Garmin guide before implementing it.

**Review requests** require an asynchronous review-token request. On API 4.2+, the store may grant, deny, or fail the request; a granted token is short-lived and is passed to the review UI method. Ask only after a positive experience and respect denials/dismissals. Never repeatedly interrupt an activity to request a review.

## Official sources

- [User Experience Guidelines](https://developer.garmin.com/connect-iq/user-experience-guidelines/)
- [App Review Guidelines](https://developer.garmin.com/connect-iq/app-review-guidelines/)
- [Publishing to the Connect IQ Store](https://developer.garmin.com/connect-iq/core-topics/publishing-to-the-store/)
- [Beta apps](https://developer.garmin.com/connect-iq/core-topics/beta-apps/)
- [Trial apps](https://developer.garmin.com/connect-iq/core-topics/trial-apps/)
- [Requesting reviews](https://developer.garmin.com/connect-iq/core-topics/requesting-reviews/)
- [Submit an app](https://developer.garmin.com/connect-iq/submit-an-app/)
- [Developer agreement and SDK](https://developer.garmin.com/connect-iq/sdk/)
- [Monetization](https://developer.garmin.com/connect-iq/monetization/)
- [Garmin brand guidelines](https://developer.garmin.com/brand-guidelines/overview/)
