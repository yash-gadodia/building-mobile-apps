# building-mobile-apps

A Claude Code **skill + starter kit** for building and shipping a series of iOS and Android apps (Expo + React Native + Supabase), so each app is easier than the last. Lives in `~/.claude/skills/` → auto-available in every project.

```bash
npx skills add yash-gadodia/building-mobile-apps
```

**Shipped with this:** Catchline (App Store) and The Bon Pet (App Store + Google Play, first release Dec 2026). Every gotcha those launches hit is logged below and in `LEARNINGS.md`.

## Known errors and fixes

The exact strings people paste into search, with the fix. Details in `LEARNINGS.md` / `PLAYBOOK.md`.

| Error | Fix |
|---|---|
| `409 CANNOT_SUBMIT_MISSING_REGULATED_MEDICAL_DEVICE_APP_DECLARATION` | App Store Connect > App Information > App Compliance > Declare Regulated Medical Device > No > Save, then add the version to the submission again. Required for Health & Fitness or Medical apps and apps whose age rating declares medical or treatment information. |
| `ITMS-90186 Invalid Pre-Release Train` + `ITMS-90062 CFBundleShortVersionString must contain a higher version` | The version is already approved, so its train is closed. Bump `expo.version` in app.json; `appVersionSource: "remote"` only bumps the build number. |
| `409 ENTITY_ERROR.RELATIONSHIP.INVALID` on `subscriptionPrices` | Create the subscription's availability before its prices. |
| `SUBSCRIPTION_GROUP_SUBMISSION_NOT_ALLOWED` | First subscriptions go in from each subscription's own page ("Add for Review"), not from the group. |
| Subscription stuck at `MISSING_METADATA` with all metadata filled | The Paid Apps Agreement is not Active yet. One-time IAPs don't need it. |
| TestFlight external testers see no build (`READY_FOR_BETA_SUBMISSION`) | External groups need beta review: submit the build for it, with sign-in details. |
| `EAS_BUILD_UNKNOWN_GRADLE_ERROR` | Run `npx expo-doctor` and fix what it flags before rebuilding; errored builds still burn quota. |
| sentry-cli `Invalid token (http status: 401)` at "Run fastlane" | The EAS env `SENTRY_AUTH_TOKEN` is stale. Update it with `eas env:update`; don't set `SENTRY_ALLOW_FAILURE`. |
| Play Console: target audience / content rating greyed out | Complete "Sign-in details" (App access) first. |
| Play Console: "Create and publish a release" locked | Every "Set up your app" task must be done; order in `PLAYBOOK.md` §11. |
| Play rejection for missing login | Restricted access needs username **and** password and instructions; the row must read "Username/phone number, password, instructions". |
| Cloudflare `error 1010` from scripts | Send a real `User-Agent` header. |

- **`PLAYBOOK.md`** — **the end-to-end launch guide**: project setup → Supabase prod → secrets discipline → Apple/ASC (incl. the API-key JWT recipe) → push → EAS → IAP/RevenueCat → legal/compliance → review prep → multi-agent hygiene → Google Play first release. Ordered as a real launch; start here when shipping.
- **`SKILL.md`** — the build-phase playbook the agent loads when building/scaffolding an iOS app: setup, RN fidelity traps, the Supabase RLS security model, testing discipline, native-module rebuilds, the sim dev loop, go-live, and a scaffold procedure.
- **`LEARNINGS.md`** — the compounding cross-project log. Append a line whenever a session teaches something non-obvious.
- **`templates/`** — drop-in baseline: `CLAUDE.md`, `.claude/rules/*`, `jest-setup.ts`, an RLS reveal-gate migration, `DEV_SETUP.md`, `GO_LIVE.md`.

Seeded from **Parallax** (Expo + RN + Supabase). To start a new app: read `SKILL.md` → *Scaffolding a new app*.

> Keep this growing. The whole point is that knowledge compounds and rabbit holes don't repeat.
