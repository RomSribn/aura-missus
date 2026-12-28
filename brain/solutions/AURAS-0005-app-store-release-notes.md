# AURAS-0005 — Release notes for every store build

Date: 2026-11-08
Status: active

## Problem
Builds went to Play Console without one place recording what is in each one, what users read in "What's new", and
in which languages. The owner asked for this on 2026-11-08: «нужны релиз notes с каждой такой сборкой, сохрани это в
скиллах, пусть где-то в misuse пишется».

## Solution
- **Every store build gets release notes.** A store build is an AAB/APK for Play Console in any track, or an iOS build
  for TestFlight / App Store. A staging APK for testers gets only a short "what to check".
- **Each build is its own release task.** The folder is `tasks/AURAT-NNNN-<platform>-release-<x-y-z>/`.
  - Step `001-release-notes` holds the notes.
  - Later steps hold the internal-testing check and the production rollout.
  - The task ends with `approved` once production is confirmed.
- **This file keeps the index below.** Add one row per build, newest first.
- **What the notes contain.** Write them in this order:
  - version and track;
  - commit, build command, artifact and its SHA-256;
  - server dependency and order;
  - the build record's env fingerprint and the first 12 characters of its native fingerprint (Android; `npm run
    ota:record` prints both);
  - what is in the build (tasks);
  - "What's new" in en-US and in all 21 Play listing languages, as one block to paste;
  - what to check before production.
- **Rules for "What's new":**
  - at most 500 characters per language;
  - each item starts with a plain hyphen `- `, never `•` (owner, 2026-11-08);
  - the app's exact UI labels and the glossary;
  - register and typography per `aura-build-rules.md` → «Translations»;
  - promise only what the server will have switched on by the time users get the build.
- **The procedure is the `aura-release` skill** in `<workspace>/.claude/skills/`: version, build, artifact, notes.

## Current Behavior

| Build | Track | Notes | Status |
|---|---|---|---|
| Android 1.5.0 (42) | internal testing → production | `AURAT-0327-001-release-notes`, check in `002` | in Google Play since 2026-12-28, ~01:30 Madrid; 11 of 11 new sign-ups started on it. The first launch no longer runs the JS of 10 December; same native fingerprint as 41, one OTA bundle reaches both |
| Android 1.4.0 (41) | OTA prod | `AURAT-0233-001-release-notes` §§ v7–v12 | 2026-12-14 … 27, 100% each: notification sounds, sessions changed on another device, trials that wait, the AI assistant, the question after an unpaid attempt, sheets closed by a swipe on their body |
| Android 1.4.0 (41) | OTA prod | `AURAT-0233-001-release-notes` § OTA 2026-12-14 → 41 (v6) | v6 `01a27448…`, 100%: 2-minute alert from the server push, no double alert, session notifications reconciled with the server (AURAT-0269) |
| Android 1.4.0 (41) | OTA prod | `AURAT-0233-001-release-notes` § OTA 2026-12-14 → 41 | v5 `01a273d0…`, 100%: session timer and 2-minute alert (AURAT-0264); notification taps at cold start open the thread (AURAT-0267); Moon discount on advisors (AURAT-0265); extension ladder, hidden until `EXTENSION_LADDER_LAUNCHED_AT` (AURAT-0252) |
| Android 1.4.0 (41) | OTA prod | `AURAT-0233-001-release-notes` § OTA 2026-12-13 → 41 | v4 `01a27075…`, 100%: Moon levels in the app, hidden until `LOYALTY_LAUNCHED_AT` (AURAT-0250, AURAT-0256); booking shows the charged amount (AURAT-0260); pt-PT plurals (AURAT-0259); no «Spent» line (AURAT-0262) |
| Android 1.4.0 (41) | OTA prod | `AURAT-0233-001-release-notes` § OTA 2026-12-12 → 41 | v3 `01a26c3a…`, 100%: text contrast palette and pale field placeholders (AURAT-0247); carries AURAT-0242 to every install |
| Android 1.4.0 (41) | OTA prod | `AURAT-0233-001-release-notes` § OTA 2026-12-11 → 41 | v2 `01a265bc…`, 10%: platform header in every BFF request (AURAT-0242) |
| Android 1.4.0 (41) | OTA prod | `AURAT-0233-002-internal-testing-ota-check` | v1 `01a25ff8…`, 100%: trial bundle, profile version 1.4.0 (AURAT-0233) |
| Android 1.4.0 (41) | internal testing → production | `AURAT-0233-001-release-notes` | built 2026-12-10: first build with over-the-air JS updates (AURAT-0230); internal testing first — OTA check on the owner's phone |
| Android 1.3.0 (40) | internal testing → production | `AURAT-0229-001-release-notes` | built 2026-12-09: consent box before paying for a session, one active-sessions read (429), booking and large text; before production — Privacy `AURAT-0209-027` |
| Android 1.2.1 (39) | production (hotfix) | `AURAT-0203-001-release-notes` | built 2026-11-09: restore crash fix (R8 keep names) |
| Android 1.2.0 (38) | production | `AURAT-0201-001-release-notes` | in production; closed 2026-11-09 (`AURAT-0201-003`) |

Earlier builds (up to 1.1.0, 37) had notes in their own task steps, en-US only: for example `AURAT-0152-009`, `0182`.

OTA updates (`AURAT-0230`, from the first Android build with OTA on). A JS-only update published over the air
gets a row here too. Its notes are a section of the target build's notes file, headed `OTA <date> → <versionCode>`,
en-US only — there is no store listing to paste into. Example row:
`| Android 1.4.0 (41) | OTA prod | AURAT-NNNN-001-release-notes § OTA 2026-12-20 → 41 | … |`. Steps: `aura-release` §4.

## Next
- iOS: when iOS releases start (`AURAT-0190`), add the App Store "What's New" and the TestFlight "What to Test" in
  the same way.
