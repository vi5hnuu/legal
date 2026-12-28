# OmniLearn legal pages

Pages: `privacy-policy`, `terms-of-service`, `accessibility`, `support`. Each folder's `current.mdx` is picked up automatically by `lib/policies.ts` (index, routes, sitemap); this README is ignored because only folders are read.

## Before launch: lawyer review required

These texts are drafts written from the app's design docs and have **not been reviewed by a lawyer**. Have them reviewed before OmniLearn is released. Points to check in particular:

- COPPA (rule updates in force since 22 Apr 2026): written retention policy (privacy §8), parental rights (§7), whether email sign-in by under-13 learners needs verifiable parental consent, and the device-ID hash / Play Integrity under the "support for internal operations" exception.
- The shared Laxmi Solutions account: Code Sprout's terms require account holders to be 18+, while OmniLearn (8+) shares the same account.
- GDPR lawful bases and the transfer mechanism to India (privacy §4, §10); India DPDP Act wording, including whether parental consent is needed for under-18 learners in India.
- US state "sharing" wording for personalised ads (privacy §6).
- Liability cap and governing law for a paid consumer app sold worldwide (terms §11, §14).

## Facts to confirm or fill in

- `{{USAGE_EVENT_RETENTION}}` and `{{CRASH_REPORT_RETENTION}}` in privacy §8: not decided yet.
- Idle guest deletion is stated as "after a period of inactivity"; the CMS currently uses 7 days. State the number if it is final.
- Server region (India, AWS ap-south-1), 30-day log rotation, 30-day deletion window and 12-month audit records are taken from Code Sprout's policy, which runs on the same services.
- Features described as rolling out: subscriptions, crash diagnostics, first-party usage events, Privacy Centre (data export), Play Integrity at guest creation, in-app content reporting. Update the pages as each ships, and update the Play Data safety form to match.
