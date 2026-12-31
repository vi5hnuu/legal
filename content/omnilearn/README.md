# OmniLearn and Code Sprout legal pages: notes for the owner

OmniLearn pages: `privacy-policy`, `terms-of-service`, `accessibility`, `support`. Each folder's `current.mdx` is picked up automatically by `lib/policies.ts` (index, routes, sitemap); this README is ignored because only folders are read. The Code Sprout pages are in `content/code-sprout/` and are covered here too, because both products share the same accounts and services.

## Placeholders to fill in before publishing

These are shown on the pages as literal `{{…}}` text until replaced. Search for `{{` before merging.

| Placeholder | Where | What to put |
|---|---|---|
| `{{OWNER_NAME}}` | OmniLearn privacy §1, §9.1, §14 and intro; OmniLearn terms intro; Code Sprout privacy intro and §13; Code Sprout terms intro | Your full legal name. It names you as the Data Fiduciary / controller ("… trading as Laxmi Solutions") and as the Grievance Officer |
| `{{POSTAL_ADDRESS}}` | OmniLearn privacy §14; Code Sprout privacy §13 | A postal address for grievances. Decide whether to use a home address or a virtual office (Play also shows your address publicly once you monetise) |

The Grievance Officer's email is laxmi.solutions.2025@gmail.com in both policies.

## Dates and notice

- All four documents take effect on **8 January 2027**.
- **Code Sprout** promises an email to every account at least **7 days** before a material change takes effect (privacy §12, terms §12). For 8 January 2027, send that email to all Code Sprout accounts **no later than 1 January 2027**. If it goes out later, move `effectiveDate` (frontmatter, the version entry and the "Effective" line in the body) to at least 7 days after the email.
- The Code Sprout version entry dated 2027-01-05 in the earlier draft of this PR was never published, so it was replaced by the 2027-01-08 entry rather than archived. The live version, 2026-10-23, stays archived as before.
- The OmniLearn pages have never been published, so their first version is dated 2027-01-08 and nothing is archived.

## Access logs and the DPDP Rules (decide before 13 May 2027)

Both policies now say that server logs are rotated out as new logs are written, with no fixed time limit and no archive. That is what the code does today: the content service's request log (no IP address) is a Docker log capped by size (5 × 10 MB per container), and the identity service logs to stdout with no retention set in the repo.

The compliance report (`docs/legal/compliance-report.md`, D9 and D11) reads the DPDP Rules 2025 as requiring access and traffic logs to be kept for **at least one year from 13 May 2027**. Nothing implements that yet, so the policies do not promise it. Before 13 May 2027: confirm the scope with a lawyer, move to time-based retention of one year with restricted access, and then update §3.6 and §8 of the OmniLearn policy and §2.4 and §8 of the Code Sprout policy.

## What the policies now describe that depends on configuration or unshipped code

Check each of these before the effective date. If one isn't true when the pages go live, change the page.

- **Guest expiry of 7 days** is the auth default (`app.guest.expiry-days`, `AUTH_GUEST_EXPIRY_DAYS`, extended on each token refresh). The production env file isn't in any repo. If production sets another value, change OmniLearn privacy §3.1, §7, §8, terms §3, support, and Code Sprout privacy §2.1, §8 and terms §2.
- **Code Sprout's guardian checkbox is not recorded.** Neither the website (web #142) nor the Android app sends `guardianConsent` or `noticeVersion` to auth, so auth's consent ledger (auth #18) writes nothing for Code Sprout. Code Sprout privacy §5 says so. Turning auth's guardian age on for `code-sprout-cms` today would also break sign-up (the web treats every 428 as "date of birth required"). Once the clients send the field, remove the "no consent record is kept for Code Sprout accounts yet" sentence.
- **No certificate names for OmniLearn learners under 18.** OmniLearn privacy §3.3, §3.4, §4, §5, §7, §8 and terms §5a describe this. It depends on:
  - the CMS letting an OmniLearn token set the age band (`PUT /v1/me/preferences`, CMS PR #62); and
  - the app declaring MINOR for a signed-in teen and ADULT for an adult, and offering the name step to adults only (`AgeBandDeclaration`, `CertificateNaming.allowedFor`, branch `feature/ui-refresh`).

  Ship both before the effective date. Until the CMS is deployed, the app keeps retrying the declaration. Meanwhile the app sends no teen's name to the server, and keeps it on the phone instead.
- **OmniLearn has no guardian step at all.** The app does not ask for or record a parent's consent; OmniLearn privacy §7 and terms §2 say so.
- **Consent withdrawal deletes the account by hand.** Auth sends `user.consent_withdrawn`, but the CMS ignores it. Until it handles it, delete the account yourself when a parent withdraws.
- **Code Sprout Android app:** the policy describes `feat/age-step` (date of birth, 13+, MINOR/unknown → teen treatment and non-personalised ads). `feat/kmp-app` without it gives everyone personalised ads by UMP choice. Ship `feat/age-step` before the effective date. The app also has **no link to the privacy policy or terms** and no terms checkbox; Code Sprout privacy §4 therefore says consent in the app is given by creating an account. Play expects a privacy-policy link in the app.
- **Play Integrity on progress sync** is behind the remote switch `play_integrity_sync` (off by default), and league eligibility needs `LEARN_LEAGUE_REQUIRES_INTEGRITY`. The policy says "when we turn this on" and "where we require it".
- **Continue with email, two-step verification and the breached-password check** are off by default in auth (`AUTH_EMAIL_SIGN_IN_ENABLED`, `AUTH_2FA_ENABLED`, `AUTH_PASSWORD_BREACH_CHECK_ENABLED`). The policy says "depending on what we offer" and "where turned on".
- **Google Play "Continue learning"** (switch `engage_continue_learning`, off by default) is listed in OmniLearn §5 as "only if we turn this feature on".
- **Backups of about 14 days** come from `BACKUP_KEEP_DAYS` (default 14) in the CMS deploy scripts. Confirm the production value.
- **Code Sprout web consent message (EEA/UK):** the old policy said an IAB TCF prompt is shown. There is none in the code; it may be set up in the AdSense console (Privacy & messaging → European regulations). The claim was removed. If the message is published, you may add a sentence back.

## Points where the code differs from what was intended (decide, then fix the code or the page)

- **A certificate named before an account became MINOR keeps its name.** Nothing clears it. OmniLearn privacy §3.3 and §3.4 say a certificate of an under-18 account never carries a name. That holds unless an adult account that already named a certificate later becomes MINOR. Before launch no such certificate exists. If it matters, hide the name on verification for MINOR accounts, or clear it when the band becomes MINOR.
- **Signed-in 13–17 learners are in leagues by default on the server.** The app turns leagues off before their first upload, so the policy's "start private" is true for the app, but the server doesn't enforce it.
- **The CMS accepts drafts and bookmark notes from guests** (CMS-21 is not fixed server-side). The OmniLearn app never sends them for children or unknown age, which is what the policy describes.
- **The age band is not in the Code Sprout data export.** It is shown in `GET /v1/me`.
- **A removed username/handle and the staff note stay in the audit log for 2 years, even after the account is deleted.** The policies say this plainly; shorten it in code if you don't want it.
- **Children's typed answers and code** are sent for checking like everyone else's; at most 3 answers per session (512 bytes each) are kept when the server's check disagrees with the app's. The policies say this.
- **Banned accounts:** auth keeps the email and username indefinitely. **Unverified accounts** are never purged (AU-16). Both are disclosed.
- **Usage events:** the old draft said the app sends usage events and gave a 12-month retention. The app sends none and the CMS has no such table, so the policy now says none are collected.

## Before launch: lawyer review required

These texts are drafts written from the code and design docs and have **not been reviewed by a lawyer**. Have them reviewed before OmniLearn is released and before the Code Sprout change takes effect. Points to check in particular:

- **DPDP Act and Rules (from 13 May 2027):** verifiable parental consent for under-18s (OmniLearn teens, under-13 guests whose progress syncs, Code Sprout 13–17); whether any Fourth Schedule exemption applies; s.9(3) "tracking or behavioural monitoring" and leagues, streak emails and anti-cheat flags for under-18s; one-year log retention (above); whether the honest "we do not yet meet" wording in OmniLearn §9.2 and Code Sprout's intro is the right approach.
- **The guardian checkbox:** who should tick it (the guardian on the device, or the young person declaring that a guardian agreed), and whether a self-declared box is acceptable until a verified method exists.
- **Consent-record retention:** 1 year after deletion (the DPDP r.8(3) floor); a limitation period may argue for longer.
- **Audit records:** 2 years with the learner's id, kept after deletion.
- **IT Rules 2021:** whether Code Sprout (and OmniLearn usernames) make us an intermediary; grievance timelines for content complaints (both policies say "acknowledge within 48 hours, respond within one month"); the 180-day retention after removal (Rule 3(1)(g)–(h)) against the 30-day erasure promise.
- **COPPA** (only if the US is a launch country): the internal-operations statement in OmniLearn §7, the device-ID hash for under-13 guests, the 7-day guest retention.
- **GDPR** (only if the EEA/UK are launch countries): lawful bases (OmniLearn §4), transfers (OmniLearn §10 no longer promises standard contractual clauses), Art. 8 parental consent, representatives.
- **US state "sharing"** wording for personalised ads (OmniLearn §6).
- **Terms:** liability cap and governing law for a paid consumer app sold worldwide (OmniLearn terms §11, §14); Code Sprout's flat ₹1,000 cap and missing consumer-rights sentence (compliance report O4, O5); user-content licence territory and duration (O6); minors and Pro purchases (C5). These were not changed in this update.

## Other facts to keep in step

- Server region (India, AWS ap-south-1) and the 30-day erasure window for the other services.
- Ad networks (OmniLearn privacy §6.1) must match `ads/build.gradle.kts` in the app: today AdMob with UMP, plus Unity Ads, Chartboost, DT Exchange (Fyber adapter) and InMobi. Update the table when a network is added or removed, and check each one is still on Google Play's Families Self-Certified Ads SDK list (one researcher could not find InMobi there).
- DT Exchange has no end-user SDK privacy policy we could find; the link points to Digital Turbine's general privacy policy. Check it before launch.
- The app-open ad format has no release unit, so the OmniLearn policy no longer mentions app-open ads. Add them back to §6 before creating a unit.
- Update the Play Data safety forms of both apps to match (device or other IDs, user IDs, email, app interactions, purchase history, approximate location from ad SDKs).
