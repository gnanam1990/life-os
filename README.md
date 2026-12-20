# Life OS

Decide with your own numbers, on your own device.

Describe what happened in one sentence. Life OS opens a case, lays out live cards for your budget, the plans you have protected and three opinions worked out in code, then waits for you to save the decision yourself. Your vault stays encrypted on your device.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="apps/landing/src/shots/app-dark-1600.webp" />
  <img src="apps/landing/src/shots/app-light-1600.webp" width="800" alt="The Life OS app. A conversation about a washing machine has opened a repair-or-replace case card with an Open board button." />
</picture>

**[Landing page](https://gnanam1990.github.io/life-os/)** · **[Download v0.1.0](https://github.com/gnanam1990/life-os/releases/tag/v0.1.0)** · Built for Burn the Chat (OpenUI Buildathon), Application track.

## How it works

1. **You type one sentence.** "The washing machine stopped draining. Repair is ₹6,500, a new one is ₹32,000, my budget this month is ₹40,000." A case opens. A figure you type is stored as owner-entered, not as a model's guess.
2. **Cards appear in the conversation.** The case, the budget, what each option does to the plans you have protected (a family trip, say), and three separate opinions. Code computes every figure; the model only arranges cards.
3. **You decide on a sealed card.** The Decide card is written by code, not the model, and only its own button saves. Nothing is bought, paid or sent.
4. **You get a Receipt.** Every call that leaves the device is listed: the endpoint, what was sent and what was held back.

- **Encrypted on the device.** One vault per role (family, money, health), encrypted with AES-GCM before it is written. No account, no telemetry.
- **Your own model.** Any endpoint that speaks the OpenAI chat format, including Ollama on your own machine. A model gets a masked copy of your text: amounts, dates, links and account numbers are taken out first.
- **Labelled values.** Every figure says where it came from: observed, owner-entered, estimated, missing or stale.
- **No model, no guessing.** With no model set up, the app says so and you enter everything by hand. It never fills in a number.

## Download

All files and `SHA256SUMS` are on the [v0.1.0 release page](https://github.com/gnanam1990/life-os/releases/tag/v0.1.0).

| Platform | File                                  | Needs                     | Signing                                              | SHA-256 (start) |
| -------- | ------------------------------------- | ------------------------- | ---------------------------------------------------- | --------------- |
| Windows  | `life-os-0.1.0-windows-x64-setup.exe` | Windows 10 or 11 · x64    | Not code-signed yet.                                 | `4aa73f20bd1e…` |
| macOS    | `life-os-0.1.0-macos-arm64.dmg`       | macOS 12+ · Apple silicon | Not code-signed or notarized yet.                    | `e4670bd287c2…` |
| Android  | `life-os-0.1.0-android.apk`           | Android 8+                | Signed with a development key, not a Play Store key. | `ed9774a94035…` |

Unsigned builds: Windows SmartScreen asks you to choose **Run anyway**; macOS needs **Open Anyway** under System Settings, Privacy and Security. Compare the SHA-256 with your download first. The web app runs from source (below). iPhone is not a download yet.

## How OpenUI does real work

Every generated card in the app is an OpenUI Lang program written by a model and checked by code before it shows.

- **The library.** `packages/openui-lib/src/library.tsx` defines 13 components (budget envelope, offer card, opinion columns, decision bar, watch card and more) with `defineComponent` and `createLibrary` from `@openuidev/react-lang`. `src/groups/` adds a component group per case kind (repair or replace, buy or wait, renew or cancel, recover money, book or hold, resolve a conflict, review a judgement). `openui generate` writes the spec the model is prompted with.
- **The prompt.** `packages/openui-lib/src/server.ts` builds the system prompt with `generateSystemPrompt` from `@openuidev/lang-core`, plus four rules: program only, use only IDs from the input, never write an amount, every opinion stance must equal the one code computed.
- **The check.** `validateProgram` parses the reply with OpenUI's `createParser` and rejects it if the root is not `Screen`, if it has parse errors or unresolved names, an unknown ID, any amount or currency symbol, or an opinion stance that differs from code.
- **The loop.** `ModelClient.generateScreen` in `packages/model/src/index.ts` sends a case description that holds IDs and labels but no figures, retries once with the validator's errors, and on a second failure returns a reason. The app then shows the Standard view, built by code, with a line saying why. The screen is never blank.
- **The render.** `apps/web` renders the program with OpenUI's `Renderer`. In the conversation (`apps/web/src/chat/parts/openui-part.tsx`) the program is validated again before it renders, and each component loads its figures by ID from code. Decide, Today and the Receipt are fixed screens and are never generated.

## Status

Checked and recorded in [`docs/PROVEN.md`](docs/PROVEN.md) and [`docs/RELEASE.md`](docs/RELEASE.md):

- **Generated boards on real cases, local model.** 12 cases of 6 kinds through the real routes and validator: `gemma4:e4b` on Ollama returned a valid board 35 of 36 times over three runs; the one miss was a cold-load timeout. Every program that came back passed the validator on the first try.
- **Local model route.** On Ollama, `gemma4:12b` produced 5 of 5 valid OpenUI programs, median 2.6 s; message reading on `gemma4:e4b` passed its schema with no digit in any model line. Measured on one Windows laptop (RTX 4080 Laptop GPU, 12 GB).
- **Encrypted vault.** Wrong key rejects the database; vault review checks pass (encryption at rest, grants and revocation, restore, clean outbound inspection); on the iPhone simulator the vault file has no plaintext SQLite header.
- **Integration.** 12 end-to-end journeys pass against the real service and web processes.
- **Installers.** The Windows installer installs, runs and uninstalls; the macOS `.dmg` mounts and the app launches and opens a vault; the Android APK passes `apksigner verify`.

Not done yet:

- **No live Monid run.** Price lookup through Monid is wired with a spending cap, but no Monid key has been used. Without one the app says "not set up" and offers manual entry.
- **Unsigned builds.** Windows is not code-signed, macOS is not signed or notarized, and the APK uses a development key.
- **Not run on a real phone.** The APK has not been installed on a device; the iPhone app has run only in the simulator.
- **No hosted model run with a real key.** The local Ollama route is the one that has been measured.

## Build from source

Requires Node 22.13 or newer.

```sh
corepack enable
export DO_NOT_TRACK=1   # required: turns off the OpenUI install-time telemetry hook
pnpm install --frozen-lockfile
pnpm lint && pnpm typecheck && pnpm test
pnpm scan:no-sample
pnpm check:isomorphic
```

`pnpm test` needs no key and no network. `pnpm test:live` runs the real-path suites and skips cleanly without keys.

```sh
pnpm dev       # service on 127.0.0.1:8787, web app on localhost:5173, OCR worker on 127.0.0.1:8791
pnpm desktop   # the Electron desktop app
pnpm e2e       # the end-to-end journeys against real processes
```

Keys go in the app's Connections screen or in `.env.local`, typed by you and never committed. To run the models on your own machine, see [`docs/LOCAL-MODELS.md`](docs/LOCAL-MODELS.md).

## Layout

`packages/` holds the product logic (`@lifeos/*`), `apps/` the hosts (service, web, desktop, mobile) and the landing page, `workers/ocr` the invoice reader, `docs/build-pack/` the plan the build follows. Nothing in the shipped app is mocked, sampled or replayed: test doubles exist only under `__tests__`, `fixtures/` and `e2e/`, enforced by `pnpm scan:no-sample`.
