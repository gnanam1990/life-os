# Post drafts

Public post drafts for the Burn the Chat entry: one for X and one for LinkedIn. The owner posts. The agent never posts, replies, likes or edits a post (HUMAN-9).

Event rule (verified 20 December 2026): a public post on X tagging @openuidev, or on LinkedIn tagging OpenUI, with a link to the build. The post has to be public.

## Slots

| Slot           | Fill with                                  | Source                                   |
| -------------- | ------------------------------------------ | ---------------------------------------- |
| `[VIDEO LINK]` | The YouTube or Loom link of the demo video | `docs/submission/links.md` once uploaded |

The repo link is filled in: https://github.com/gnanam1990/life-os. If the owner would rather link the landing page (https://gnanam1990.github.io/life-os/), it is also one link and the count does not change.

## Rules before posting

- Every claim in the post has a row in `docs/PROVEN.md` or `docs/RELEASE.md`. A claim with no row is cut.
- No Monid claim. No Monid key was used, so there is no live price lookup to show. Mention Monid only if a real Monid call is in the video, and then as plain text unless the owner has confirmed its handle.
- No amount, no name, no key, no unrelated personal data in the text or the image.
- "Runs on a local model" is backed by the Ollama rows in `docs/PROVEN.md`. Do not say it never uses a hosted model: the owner can point it at any endpoint.
- Post publicly. After posting, open the post in a signed-out browser window and check it shows, tags OpenUI and carries the link.

## X post

Counts use 23 characters for each link, including the `[VIDEO LINK]` slot (how X counts links). The post is 278 characters, under the 280 limit of a standard account.

```
Life OS: describe a decision in one sentence and @openuidev cards open for your budget, protected plans and three opinions computed in code. You save on a sealed card. Encrypted on your device, runs on a local model.

Video: [VIDEO LINK]
Code: https://github.com/gnanam1990/life-os
```

### Optional replies in the same thread

Reply 1 (248 characters):

```
How OpenUI does the work: a model writes each card as an OpenUI Lang program from IDs and labels, never figures. Code validates it, then the Renderer shows it. If it fails twice, a plain view built by code appears. The model never writes an amount.
```

Reply 2 (189 characters):

```
Every call that leaves the device is a row on the Receipt: the endpoint, what was sent and what was held back. A model only ever sees a masked copy, with amounts, dates and links taken out.
```

Both replies are backed by `docs/PROVEN.md` ("Screen pipeline sends no amounts", "Generated boards on real cases", "Read a message on Ollama") and the e2e receipt journey.

### Only if a real Monid call is in the video

Add this as a third reply (109 characters); otherwise leave it out:

```
Prices in the video come from a live Monid lookup, run under a spending cap I set, and listed on the Receipt.
```

## LinkedIn post

Tag OpenUI by typing `@OpenUI` in the composer and choosing the company page from the list, so that it becomes a real tag. Check that it did. The text is 722 characters, tag line included, with both links counted as 23 (LinkedIn allows 3,000).

```
@OpenUI

Life OS turns one sentence about a decision into a case you can work through. Describe what happened, say a washing machine that broke before a family trip, and live cards open for the budget, what each option does to the plans you have protected, and three separate opinions computed in code. A model writes each card as an OpenUI program; code checks it and fills in every figure. The decision saves only from a sealed card you press, and every outside call is listed on a Receipt. The vault stays encrypted on your device, and it runs on a local model through Ollama. Windows, macOS and Android builds are free to download. Built for Burn the Chat.

Video: [VIDEO LINK]
Code: https://github.com/gnanam1990/life-os
```

## After posting

- [ ] The post is public and opens when signed out.
- [ ] The tag to OpenUI is live (a link, not plain text).
- [ ] The link in the post opens.
- [ ] The post URL is saved in `docs/submission/links.md` and on the form, if the form asks for it.
