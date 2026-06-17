# ReelKeep Privacy Policy

**Effective date:** 18 June 2026
**Last updated:** 18 June 2026
**Contact:** urmillive@gmail.com

ReelKeep ("we", "us", "the app") is a personal bookmark manager for
social-media content. This policy explains what we collect, why, where it
goes, and how you control it. It's deliberately short and plain.

## 1. What we collect

When you use ReelKeep, the following data is stored:

- **Account data:** email address, display name (if you set one), password
  hash (we never store the password itself — it's hashed with bcrypt).
- **Saved links:** the URL you save, the raw caption / DM / note text you
  paste in, the AI-generated title, summary, and tags, and timestamps.
- **Usage events:** server-side request logs (method, path, your user ID,
  response status, duration in ms) for one purpose — debugging crashes and
  abuse. These logs are retained for 30 days then deleted.

We do **not** collect:

- Your phone contacts, calendar, photos, microphone, camera, or location.
- Device identifiers beyond what your platform (iOS / Android) ships in
  standard crash reports.
- Any analytics about which screens you visit or how long you stay.
- Behavioural / advertising IDs. We have no ads.

## 2. Where it's stored

- Account data and saved links live in our PostgreSQL database hosted on
  Indian / EU infrastructure (region currently: Mumbai).
- Authentication tokens are stored on your device in the platform's secure
  storage (Keychain on iOS, EncryptedSharedPreferences on Android).
- Backups are encrypted at rest and retained for 14 days for disaster
  recovery.

## 3. AI providers

When you save a link with auto-summary enabled, the URL and any raw text
you provide are sent to one of these third-party AI services to generate a
title, summary, and tags:

- **Google Gemini API** (primary): https://ai.google.dev/gemini-api/terms
- **Groq Cloud** (fallback if Gemini is unavailable): https://groq.com/privacy-policy

Both providers process the request to generate the response and may retain
data for abuse monitoring per their own policies (typically 30 days).
**Do not paste private credentials, full personal documents, or anyone
else's private messages into the raw-text field** — once sent, we can't
unsend it.

If you disable auto-summary at save time (the toggle on the Save screen),
nothing is sent to either AI provider.

## 4. Third-party tracking

There is none. We do not embed Google Analytics, Facebook SDK, Meta Pixel,
Sentry, Mixpanel, Amplitude, Posthog, or any other analytics or
advertising SDK. The mobile app makes API calls only to our own server
(`api.reelkeep.app`) and to the AI provider on your behalf.

## 5. Sharing

We don't sell your data. We don't share it with advertisers, brokers, or
"partners". We only share data when:

- You explicitly export it (see Section 7).
- A valid Indian legal order under applicable law compels disclosure.
- We need a sub-processor strictly to operate the service (currently:
  Google Gemini, Groq Cloud, and our database host). Their access is
  limited to what's necessary for that service.

## 6. Children

ReelKeep is not directed at users under 13. If you believe a child is
using the service, email us at support@reelkeep.app and we'll close the
account.

## 7. Your rights (and what you can do today)

You can, at any time:

- **See your data:** every saved link is visible in the app's Library.
- **Edit your data:** tap any saved link and use the Edit / Archive /
  Delete actions.
- **Export your data:** email export@reelkeep.app from your account email
  and we'll send a JSON dump within 7 business days.
- **Delete your account and all its data:** email
  delete@reelkeep.app from your account email. We process deletion
  requests within 30 days, after which only de-identified system logs
  (no email, no link content) may remain for up to 90 days for security
  forensics.

## 8. India DPDP Act 2023 specifics

ReelKeep is operated from India and is subject to the Digital Personal
Data Protection Act, 2023.

- **Data Fiduciary:** ReelKeep (Urmil Patel, sole proprietor). Address
  available on request via support@reelkeep.app.
- **Purpose of processing:** to provide the bookmark management service
  you signed up for, and nothing else. We rely on the "specified purpose"
  ground (the service you asked for), not on tracking-based consent.
- **Cross-border transfers:** the AI providers in Section 3 may process
  data in countries outside India (United States primarily). This is
  permitted under DPDP transitional rules; we will move to in-region AI
  providers when commercial options are available.
- **Children's data:** processing of personal data of children (under 18
  in India) requires verifiable parental consent under DPDP. We do not
  knowingly process such data — see Section 6.
- **Data Protection Officer / Grievance Officer:** Urmil Patel,
  support@reelkeep.app. Response within 7 working days.
- **Right to erasure / correction / nomination:** exercise via
  delete@reelkeep.app, support@reelkeep.app, or in-app where available.

## 9. Security

- All API traffic uses HTTPS (TLS 1.2+).
- Passwords are bcrypt-hashed with a per-user salt — we cannot recover
  your plaintext password, only let you reset it.
- JWT access tokens are short-lived (15 minutes) and refresh tokens are
  rotated.
- We don't have a "view any user's data" admin tool. Database access is
  limited to the founder and is logged.

If you spot a security issue, please email security@reelkeep.app — we'll
acknowledge within 48 hours.

## 10. Changes to this policy

We'll update this document if the data we collect changes. Material
changes are announced inside the app at least 14 days before they take
effect.

---

Questions? support@reelkeep.app
