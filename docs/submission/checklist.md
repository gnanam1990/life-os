# Submission checklist — 2026-12-20

Every row ticked or marked as the owner's. Source: `docs/build-pack/07-demo-and-submission/submission-checklist.md`. Entries close 20 December 2026, 11:59 PM PT.

## The form

| Form field                                                                     | Who                                                                                       | State                                  |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- | -------------------------------------- |
| Project name (title, ≤80 chars)                                                | Owner chooses from T1–T4 in `entry-text.md` (T2 recommended)                              | OWNER                                  |
| One line (30–400 chars)                                                        | Owner chooses from L1–L3 in `entry-text.md` (L1 recommended)                              | OWNER                                  |
| Track: Application                                                             | Owner                                                                                     | OWNER                                  |
| Repo or package link                                                           | https://github.com/gnanam1990/life-os                                                     | DONE — repo public                     |
| Video (~1 minute, YouTube or Loom)                                             | Owner records and uploads (HUMAN-9); script in `07-demo-and-submission/demo-script.md`    | OWNER                                  |
| Public post on X tagging @openuidev (or LinkedIn tagging OpenUI) with the link | Owner posts (HUMAN-9); drafts in `x-thread-draft.md`                                      | OWNER                                  |
| Live link (optional)                                                           | Landing page https://gnanam1990.github.io/life-os/ if the owner wants to fill it          | OWNER                                  |
| Best Use of Monid box                                                          | Tick only if a real Monid call is visible in the video (HUMAN-10). No Monid key was used. | OWNER — leave unticked as things stand |
| Public fields carry nothing private                                            | Owner check at submit time                                                                | OWNER                                  |
| Eligibility (18+, solo/team)                                                   | Owner's own confirmation                                                                  | OWNER                                  |
| Submit before 20 Dec 2026 11:59 PM PT                                          | Owner                                                                                     | OWNER                                  |

## Before the form

| Item                                                  | State                                                                                                              |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Repo public                                           | DONE — https://github.com/gnanam1990/life-os, clean history                                                        |
| Release                                               | DONE — v0.1.0 with Windows `.exe`, macOS arm64 `.dmg`, Android `.apk` and `SHA256SUMS` (`docs/RELEASE.md`)         |
| Landing page                                          | DONE — https://gnanam1990.github.io/life-os/ on GitHub Pages                                                       |
| Entry text claims only what is proven                 | DONE — claims mapped row by row in `entry-text.md`                                                                 |
| README matches the product and has an honesty section | DONE — README "Status" lists what is confirmed and what is not                                                     |
| OpenUI's real work visible in the repo                | DONE — `packages/openui-lib`, `packages/model`, README "How OpenUI does real work"                                 |
| Every URL in README and post drafts opens             | DONE — `node docs/submission/link-check.mjs` passes; re-run after the video and post links are added               |
| No key, token or personal data in the repo or history | DONE — `.env.local` is gitignored and never committed; `docs/build-pack/08-reference/env.example` holds names only |
| No sample or hardcoded case data in the shipped build | DONE — `pnpm scan:no-sample` passes                                                                                |
| Video                                                 | OWNER — record, upload, then add the link to README, `links.md` and the post                                       |
| Post                                                  | OWNER — post from `x-thread-draft.md` after the video link exists                                                  |
| Submit                                                | OWNER                                                                                                              |

## After submitting

All rows are the owner's; the entry, video and post links go in `docs/submission/links.md`.
