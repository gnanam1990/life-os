# Entry text — ready for the owner to choose and submit

Source draft: `docs/build-pack/07-demo-and-submission/writeup-draft.md`. Counts verified below with `node` (string length). The owner records, uploads, posts and submits (HUMAN-9, HUMAN-10). Nothing here is submitted by an agent.

Entries close 20 December 2026, 11:59 PM PT. Form fields: name, one line on what it does, track (Application), repo or package link, demo video of about one minute (YouTube or Loom), live link optional.

## Title options (max 80 characters)

| #   | Title                                                     | Characters |
| --- | --------------------------------------------------------- | ---------: |
| T1  | Life OS                                                   |          7 |
| T2  | Life OS: decide with your own numbers, on your own device |         57 |
| T3  | Life OS: one sentence in, a saved decision out            |         46 |
| T4  | Life OS: a conversation that opens live decision cards    |         54 |

## One-line options (30 to 400 characters)

| #   | One line                                                                                                                                                                                                                                                                                                                      | Characters |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------: |
| L1  | Describe a decision in one sentence and Life OS opens a case: OpenUI cards for your budget, the plans you protect and three opinions computed in code, then a sealed Decide card only you can save. Every outside call gets a Receipt, the vault stays encrypted on your device, and it runs on a local model through Ollama. |        317 |
| L2  | A conversation that opens cards, not paragraphs. A model writes each card as an OpenUI program, code checks it and fills in every figure, and the decision saves only from a sealed card you press. Encrypted vault on your device; works with a local model.                                                                 |        253 |
| L3  | Repair or replace a broken washing machine without breaking the trip budget: type one sentence, see what each option does to your protected plans, read three opinions computed in code, and save the decision yourself. Windows, macOS and Android.                                                                          |        244 |

## Recommendation

**T2 + L1.** T2 is the landing page's own headline, so the entry, the page and the README say the same thing. L1 names every step a judge will see in the video (sentence, case, cards, sealed Decide card, Receipt) and the two things that make it different (encrypted on the device, local model), and every claim in it has a row below.

## Links

- Repo: https://github.com/gnanam1990/life-os (public)
- Live link (optional field): https://gnanam1990.github.io/life-os/ — the landing page, with downloads for Windows, macOS and Android. It is not a hosted copy of the app.
- Release: https://github.com/gnanam1990/life-os/releases/tag/v0.1.0

## Honesty — claims checked against docs/PROVEN.md and docs/RELEASE.md on 2026-12-20

| Claim                                                       | Evidence                                                                                                                                                  | State                                                                                        |
| ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| OpenUI cards generated from the case                        | PROVEN "Generated boards on real cases": `gemma4:e4b` 35/36 valid over three runs on 12 cases of 6 kinds, through the app's ModelClient and validator     | confirmed on the local route (Windows, RTX 4080 Laptop, Ollama)                              |
| Runs on a local model through Ollama                        | PROVEN "Local route on Ollama" (5/5 valid programs, median 2.6 s) and "Read a message on Ollama"                                                          | confirmed                                                                                    |
| Code computes every figure; the model sends and writes none | PROVEN "Screen pipeline sends no amounts" (e2e T08 + unit test); validator rejects any amount                                                             | confirmed                                                                                    |
| Three opinions computed in code                             | opinions tests; validator rejects a stance that differs from code                                                                                         | confirmed                                                                                    |
| Sealed Decide card only you can save                        | Decide is a fixed screen; `apps/web/src/features/first-case/__tests__/first-case.test.tsx` asserts its tree contains no generated Renderer                | confirmed                                                                                    |
| Every outside call gets a Receipt                           | e2e receipt view journey; receipts persist into the vault                                                                                                 | confirmed                                                                                    |
| Vault encrypted on the device                               | PROVEN "Wrong key rejects the database", vault review rows (encryptionAtRest=pass), iOS simulator vault has no plaintext header                           | confirmed                                                                                    |
| Windows, macOS and Android builds                           | PROVEN "Windows NSIS installer"; RELEASE.md checks: Windows install/run/uninstall, macOS `.dmg` launches and opens a vault, APK passes `apksigner verify` | confirmed as built and checked; APK not run on a real phone; all three unsigned or dev-key   |
| Public prices through Monid                                 | lookup broker wired, NOT_SET_UP without a key (e2e T06)                                                                                                   | NOT a live run — no Monid key was used. Do not claim it, and do not tick "Best Use of Monid" |
| Hosted model endpoint                                       | PROVEN "Live model screen generation" (HUMAN-5)                                                                                                           | not confirmed — only the local route is measured                                             |

None of T1–T4 or L1–L3 mentions Monid. Keep it that way unless a real Monid call is shown in the video (HUMAN-10).

Note: the PROVEN row "M20 Android build" (no SDK, 2026-12-19) predates the release; the APK build and its checks are recorded in `docs/RELEASE.md`.
