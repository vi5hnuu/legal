# OmniLearn legal pages

Pages: `privacy-policy`, `terms-of-service`, `accessibility`, `support`. Each folder's `current.mdx` is picked up automatically by `lib/policies.ts` (index, routes, sitemap); this README is ignored because only folders are read.

## Before launch: lawyer review required

These texts are drafts written from the app's design docs and have **not been reviewed by a lawyer**. Have them reviewed before OmniLearn is released. Points to check in particular:

- COPPA (rule updates in force since 22 Apr 2026): written retention policy (privacy §8), parental rights (§7), whether email sign-in by under-13 learners needs verifiable parental consent, and the device-ID hash / Play Integrity under the "support for internal operations" exception.
- The shared Laxmi Solutions account: Code Sprout's terms (from 29 Dec 2026) require account holders to be 13+, with a parent's or guardian's permission under 18; OmniLearn (8+) offers sign-in only at 13+, so under-13 learners are guest-only.
- GDPR lawful bases and the transfer mechanism to India (privacy §4, §10); India DPDP Act wording, including whether parental consent is needed for under-18 learners in India.
- US state "sharing" wording for personalised ads (privacy §6).
- Liability cap and governing law for a paid consumer app sold worldwide (terms §11, §14).

## Facts to confirm or fill in

- `{{USAGE_EVENT_RETENTION}}` and `{{CRASH_REPORT_RETENTION}}` in privacy §8: not decided yet.
- `{{GRIEVANCE_OFFICER_NAME}}` and `{{POSTAL_ADDRESS}}` in privacy §14: to be filled in by the owner.
- Idle guest deletion is stated as "after a period of inactivity"; the auth service defaults to 7 days (`AUTH_GUEST_EXPIRY_DAYS`, extended on each token refresh), but it is configurable. State the number if it is final.
- Server region (India, AWS ap-south-1), 30-day log rotation, 30-day deletion window and 12-month audit records are taken from Code Sprout's policy, which runs on the same services.
- Features described as rolling out: subscriptions and first-party usage events. Crash diagnostics are described conditionally (no crash SDK ships yet). Update the pages as each ships, and update the Play Data safety form to match.
- Ad networks (privacy §6.1) must match the AdMob mediation adapters in the app's `gradle/libs.versions.toml`; update the table when a network is added or removed.
- DT Exchange has no end-user SDK privacy policy we could find; the link points to Digital Turbine's general privacy policy. Check it before launch.
- Decided behaviour the pages describe (being built in the app in parallel; check before release): learners under 13 send card reports with a reason only (no note), and their bookmark notes stay on the device; adults are in leagues by default, while "Others can find me" and "Share my progress" stay off until chosen on the first visit to Social; teens start with all three off.
