# Play Store Readiness Audit — CecerUs (Android)

Audit date: 2026-12-08 · Scope: repo `CECUREUS_DEV` @ `main` (HEAD `1123345`), audited point by point
against the current Google Play submission requirements (verified from official Google sources in
December 2026 — key sources listed at the end). Companion docs: [PLAY_STORE.md](PLAY_STORE.md)
(listing + release plan), [TABLE_BACKEND.md](TABLE_BACKEND.md) (backend integration + limits),
[BACKEND_BLOCKERS.md](../BACKEND_BLOCKERS.md).

## Verdict

**Not eligible to submit yet.** The app itself is technically in good shape (AAB build config,
API 36 target by default, INTERNET-only permission posture, signing/versionCode handled by EAS),
but there are **3 submission blockers** and a set of required Console declarations and listing
assets that do not exist yet. Everything missing is listed below as numbered points.

---

## 1. Hard blockers — submission will fail (or should not happen) until fixed

**PSA-1. The app currently ships against an unauthenticated backend API (B-00).**
With `EXPO_PUBLIC_BACKEND=table` (the current `.env.local`), every feature reads/writes
`https://eap.cecureus.com/api/{table}` with no server-side auth: employee rows (including
`emp_password`, `emp_otp`), counsellor bank/PAN data and booking rows are readable and writable
by anyone who has the URL (documented in TABLE_BACKEND.md §"Limits of this setup" item 1, and
BACKEND_BLOCKERS.md B-00). Play's User Data policy requires that personal/sensitive data (and
this is health-adjacent data) is handled securely; a public no-auth API also violates the
Behavior-transparency/secure-handling expectations and creates DPDP Act 2023 breach liability
independent of Play.
**Fix (already specced in TABLE_BACKEND.md §"Fix"):** implement the two HTTPS OTP endpoints on a
CecerUs server, switch `EXPO_PUBLIC_BACKEND=api`, and switch off public `/api/{table}` access.
The client is already dual-backend — no screen changes needed.

**PSA-2. Live SMS-gateway credentials are bundled into the client.**
`.env.local` (DEV machine) sets `EXPO_PUBLIC_SMS_URL_TEMPLATE` to the SMSIntegra endpoint with
real `uid`/`pwd`/`entityid`/`tempid` values. Any `EXPO_PUBLIC_*` value is compiled into the app
bundle and is trivially extractable from the APK/AAB; anyone who extracts it can send SMS on
CecerUs's DLT account (cost/abuse risk) and read the gateway's responses. TABLE_BACKEND.md says
this is staging-only ("rotate credentials after testing") — it must not exist in any production
or Play-distributed build.
**Fix:** move the SMS send server-side (part of PSA-1's relay), set the gateway vars only in
`eas secret`/EAS environment config if ever needed, and rotate the current credentials.

**PSA-3. Legal URLs must be live before upload.** The app points at
`https://cecureus.com/privacy-policy` and `https://cecureus.com/terms` (B-15). Play requires an
active, publicly reachable, non-geofenced HTTPS page (not a PDF) for the privacy policy — linked
from the Console and from inside the app (the in-app Privacy screen already links it, good).
Both pages must exist and match the Data safety form. *(Could not be verified from this audit
environment — the sandbox cannot reach cecureus.com; verify manually before submission.)*

## 2. Console declarations — every item below must be completed on the App content page

**PSA-4. Data safety form** — must match real behaviour. In table mode the sign-in flow
downloads the **entire `employee_list` table (~3 MB) to the device** and the app reads other
employees' rows (TABLE_BACKEND.md item 4); sign-up details are additionally shared to the
CecerUs team via a WhatsApp deep-link to +91 72005 00221, and the SMS gateway receives the
user's mobile number + OTP text. All of that must be declared (collected/shared), or — better —
made unnecessary by PSA-1's server relay, after which the draft table in PLAY_STORE.md becomes
accurate as-is.

**PSA-5. Account deletion web link.** Play requires (a) an in-app deletion path —
`delete-account.tsx` exists, good — and (b) an **external web URL for deletion requests**,
declared in the Data safety form. The web page does not exist yet (B-13/B-15). Note the
table-mode flow currently only marks `status='Cancel'`/`'DeActive'`; the Data safety answers
and the web page must describe what actually happens to the data.

**PSA-6. Content rating (IARC questionnaire)** — not yet done; mandatory before any track.

**PSA-7. Ads declaration** — the app has no ad SDKs; declare "no ads".

**PSA-8. Target audience & content** — declare an adults-only audience (corporate wellbeing).
No child audience → Families policy not triggered, but the declaration itself is mandatory.

**PSA-9. Financial features declaration** — mandatory for every app even when certifying
"none". Phase 1 has no payments — certify none.

**PSA-10. Health apps declaration** — a counselling/mental-health app triggers the Health apps
declaration form (plus the privacy-policy and prominent-disclosure requirements that come with
it). PLAY_STORE.md already flags this — it must actually be completed, and expect longer first
review times for health apps.

**PSA-11. News / government / gambling / COVID declarations** — not applicable; certify
"Not present" where the Console asks.

**PSA-12. App access (reviewer credentials).** The app is OTP-gated, but Play reviewers must be
able to log in without receiving a real SMS. Provide a fixed test account (staging number that
is always `Active` with a known/fixed OTP) in the App access form — PLAY_STORE.md already plans
this ("fixed review OTP"); it must exist once PSA-1's server-side OTP lands, otherwise reviewers
cannot pass the login screen and the app will be rejected.

**PSA-13. Package-name registration (2026 program).** `com.cecureus.app` will be
auto-registered on first Play upload — nothing to do in the repo, just don't change the package
name after first upload.

## 3. Store listing assets — missing or non-compliant

**PSA-14. Short description draft is 82 characters** ("Confidential counselling,
self-assessments and wellbeing tools at work and beyond.", PLAY_STORE.md) — the limit is 80.
Trim, e.g. "Confidential counselling, assessments and wellbeing tools for work." (67 chars).

**PSA-15. App icon.** `assets/images/icon.png` is 1024×1024 **RGB (no alpha)**. The Play
listing icon must be **512×512, 32-bit PNG with alpha, ≤1 MB**. Regenerate from the final logo
(PROJECT_STATUS already flags the current icon as interim).

**PSA-16. Feature graphic (1024×500, JPEG or 24-bit PNG, no alpha)** — does not exist in the
repo yet. Required before the listing can publish.

**PSA-17. Screenshots.** Minimum 2 phone screenshots (PNG/JPEG, each side 320–3,840 px, ≤8 MB,
9:16 and/or 16:9) plus the optional-but-recommended 4 large-screen (tablet) shots at
1080–7,680 px. None captured yet — take them from the preview build (PLAY_STORE.md lists the
screens to capture).

**PSA-18. Title / full description** — fine as drafted ("CecerUs", 8 chars; full description
well under 4,000 and free of banned wording). No action.

## 4. Technical requirements — in good shape; verify at first real build

- **PSA-19. AAB + signing + versionCode:** `eas.json` production profile builds an app bundle
  with `autoIncrement`, Play App Signing auto-enrols new apps. OK — no action.
- **PSA-20. Target API:** Expo SDK 58 / RN 0.88.1 target Android 16 (API 36) by default — meets
  the Aug 31 2026 requirement (and the older API 35 bar). **Verify** in the first built AAB
  (`aapt dump badging`). Note: README/PROJECT_STATUS/PLAY_STORE.md still say "SDK 57 / RN 0.86"
  — stale doc text (tracked in the stress-test issue).
- **PSA-21. 16 KB page sizes:** RN 0.88 + new architecture are 16 KB-ready; confirm with
  `zipalign -C -P 16` on the first AAB (mandatory since Nov 1 2025 for API 35+ targets).
- **PSA-22. 64-bit:** satisfied by RN's default ABIs (`arm64-v8a` included). OK.
- **PSA-23. Vitals thresholds:** user-perceived crash ≤1.09%, ANR ≤0.47% — there is no crash
  reporting SDK in Phase 1, so rely on the automatic pre-launch report (runs on every AAB
  upload) and fix what it reports before promoting tracks.
- **PSA-24. Sensitive permissions:** none used — manifest is INTERNET (+VIBRATE) only and the
  `blockedPermissions` list strips camera/mic/location/storage/overlay. No Play permission
  declarations will be needed. OK.

## 5. Account & release plan (unchanged from PLAY_STORE.md, restated for completeness)

- **PSA-25. Organisation account + D-U-N-S.** The plan is an organisation account
  (`connect@cecureus.com`); D-U-N-S can take up to 30 days — start now. If a **personal**
  account created after Nov 13 2023 is used instead, production access is gated behind a closed
  test with **≥12 testers opted in continuously for 14 days** plus a production-access
  application.
- **PSA-26. Release sequence:** internal track (≤100 testers, no data-safety display) →
  pre-launch report → closed test → production (staged rollout from the second release onward;
  first release cannot be staged). Review times: up to 7 days or longer.

## 6. Stress test snapshot (same commit)

| Gate | Result |
|---|---|
| `tsc --noEmit` | pass |
| `expo lint` | **fail** — 1 error (`console.log`, sign-in.tsx:43) |
| `jest --ci` | **fail** — 4/193 tests (article list/detail tests) |
| `expo-doctor` | **fail** — 9 packages behind SDK 58 expected versions |
| `npm audit` | **fail** — 31 findings (1 critical, 1 high = zod) |
| `expo export --platform android` | pass (Hermes bundle builds) |

Details + proposed fixes are filed as a separate issue (code cleanup; no behaviour changes).

## Sources (official Google pages verified during the December 2026 research)

- Play Console Help: Get started (fee) `6112435`; account types/D-U-N-S `13634885`, `13628312`;
  identity verification `10841920`; new-personal-account testing gate `14151465`; target API
  table `11926878`; Play App Signing `9842756`; Data safety `10787469`; privacy policy &
  App content `9859455`, `9888076`; account deletion `13327111`; listing assets `1078870`,
  `9866151`; metadata `9898842`; content rating `9898843`; ads/target audience `9867159`;
  news `10523915`, `16189314`; health `9878878`; financial features `9876821`; UGC `9876937`;
  AI content `13985936`, `17262077`; behaviour transparency `9888077`; device/network abuse
  `9888379`; permissions `9214102`, `12579724`, `16909972`; tracks `9845334`; pre-launch report
  `9844487`; staged rollout `6346149`; review times `9859751`; vitals/technical quality
  `17492799`; version codes `17367361`; package-name registration `16761053`, `16984799`.
- developer.android.com: `guide/app-bundle`, `google/play/requirements/target-sdk`,
  `guide/practices/page-sizes`, `google/play/integrity/overview`.
- Android Developers Blog: 16 KB page sizes (2025/05), developer verification (2025/08, 2026/06).
