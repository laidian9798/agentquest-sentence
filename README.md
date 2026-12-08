# One Sentence to Grow AgentQuest

[![make.fun](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)
<!-- TODO(coordinator): replace agentquest-sentence below with the real repository name once it is created, so the rank/reward badges point at this repo. -->
[![rank](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/laidian9798/agentquest-sentence/rank.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)
[![reward](https://make.fun/badge/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750/laidian9798/agentquest-sentence/reward.svg)](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750)

Entry for the [One Sentence to Grow AgentQuest](https://make.fun/bounty/u-zainu-mutaqin-one-sentence-to-grow-agentquest-213d9750) bounty on [make.fun](https://make.fun).

## The sentence

> Put a visible empty badge slot on every user's public streak page labelled 'today's check-in', and let them fill a friend's slot by sending one link — the empty slot recruits, and every send turns one check-in into two.

## What it is

One sentence, one idea: put a visible, empty, labelled badge slot on every
user's public streak page, and let the user fill a friend's slot by sending
one link.

## Why it grows AgentQuest

- **The empty slot recruits.** A public streak page is already seen by
  others; an empty slot labelled "today's check-in" is a visible gap that
  asks to be filled. Every profile view becomes an invitation, not just a
  record.
- **Every send doubles a check-in.** One link fills a friend's slot, so a
  single check-in turns into two: the sender checks in, the friend checks
  in too. That is more daily check-ins from the same amount of effort, and
  each filled slot is another badge minted.
- **It builds on what exists.** Profiles, badges and check-ins stay exactly
  as they are — this adds one slot and one link to the flow, so it is a
  change someone could build and run soon, not a different product.
- **It compounds.** Each new friend who fills a slot gets their own public
  streak page with its own empty slot, so the loop repeats without any
  extra marketing.

## How to run

```sh
node main.ts
```

The program writes the sentence to `/output/entry.txt` and nothing else.
It is deterministic: no input, no network, no randomness, no clock.
Node 24, standard library only.

Before writing, the program checks the entry against the bounty gate
(UTF-8 text, 1–240 characters, not only white space), then reads the file
back and verifies it byte for byte. The sentence is 219 characters
(221 bytes UTF-8), inside the gate.

## License

MIT — see [LICENSE](LICENSE).
