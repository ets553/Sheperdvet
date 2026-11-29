# Framework request: app shell, Apple and Facebook sign-in

Prompt for the SaaS starter (framework) chat. Paste everything below the line.

---

We're building our first consumer mobile app on this framework, and I need framework-level support for it. These are generic capabilities that any product built on the template should get. Keep them product-agnostic and configurable, with the real values (app names, IDs, keys) in the rebrand/config file (A2) and environment variables, not hard-coded.

Background
- Sign-in already runs on Better Auth (A1b is done).
- Decision: the consumer app ships to the App Store and Google Play as our existing Next.js mobile website inside a native app shell (Capacitor or similar). One codebase; the shell adds native features.
- Consumers use the app for free. All payments stay on the website. Nothing is sold inside the app, so Apple/Google in-app purchase rules don't apply.

Please plan and build the following. For each item: tell me whether it already exists, what you'd change, which roadmap item it belongs to (existing ID or a new one), and rough effort.

1. Social sign-in: Apple and Facebook
   - Add Sign in with Apple and Facebook login as Better Auth social providers, alongside the existing magic link and Google.
   - Each provider can be switched on or off per product in config.
   - Account linking: if someone signs in with Apple, Facebook or Google using an email that already has an account, they land in the same account, not a duplicate.
   - Apple "Hide My Email" relay addresses must work. Our transactional emails (Resend) must still reach them, so document the step of registering our sending domain with Apple's private email relay.
   - Meta requires a data deletion callback (or instructions URL) for apps using Facebook Login. Add the endpoint and wire it to account deletion (item 5).
   - Apple's rule: an iPhone app that offers Google or Facebook sign-in must also offer an equivalent privacy-focused option. Sign in with Apple covers this. Make it impossible to enable Google/Facebook in the iOS app without Apple enabled.

2. App shell support
   - Set up the native shell project (iOS and Android) that loads the production site, with app name, bundle IDs, icons and splash screen coming from the rebrand config.
   - OAuth inside the app: Google and others block sign-in inside embedded web views. Sign-in must open in the system browser / secure auth session and return to the app with the session set.
   - Magic links: email links must open the app when it's installed (iOS Universal Links via apple-app-site-association; Android App Links via assetlinks.json), and fall back to the website when it isn't. Serve both files from the framework.
   - Sessions must persist in the shell (cookies/storage across app restarts) and work with our security headers.
   - A way for pages to detect "running in the app" (e.g. to hide web-only things like billing links).

3. Push notifications
   - Register device tokens per signed-in user (APNs for iOS, FCM for Android); remove them on sign-out or when invalid.
   - Make push a delivery channel of the B2 notifications system, next to in-app and email, with per-user preferences.
   - B2 must cover consumers, not only business members.

4. PWA groundwork
   - Web app manifest, service worker, offline fallback page, install prompt. Promote PWA from nice-to-have to the roadmap; the app shell builds on it.

5. In-app account deletion
   - Apple requires apps that allow account creation to let users delete their account inside the app. Add "Delete my account" for consumers (and members), with confirmation, a clear explanation of what's deleted, and an email receipt. Reuse B6 soft deletes and data export where possible, and log it in the audit log.

6. App Store / Play requirements helpers
   - Generate or document what reviewers need: privacy policy and terms URLs (from A2 legal pages), Apple privacy manifest / data-use disclosures, Google Play data safety answers, and demo reviewer sign-in (reviewers can't receive magic links, so we need a safe review-only login).

7. Build and release
   - Scripts and CI steps to build signed iOS and Android releases, plus a short doc on store accounts, certificates and release steps. Keep secrets out of the repo.

Constraints
- Don't break the existing web app, magic link, Google sign-in or the 335 tests. Add tests for the new providers, account linking, deletion and device-token handling.
- Everything above must be off by default for products that don't ship an app.

Please reply with:
- What exists today vs. what's new for each item, with roadmap IDs.
- A proposed order of work, with what can be tested on the website before the shell exists.
- Anything you need from me (Apple Developer and Google Play accounts, Meta app, keys, domains).
