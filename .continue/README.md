# `.continue/` — the queue

> **Status:** `ACTIVE` · Last reviewed December 1, 2026, repository at 0.1.11

Work in progress: drafts, plans under discussion, notes on things still being
built, briefings for picking the work back up later.

**The norm this folder obeys lives once, in the fleet standard:**
[samirhvbr/repodocs `docs/conventions.md`](https://github.com/samirhvbr/repodocs/blob/master/docs/conventions.md)
— §1 (queue vs. record) and §2 (this README is mandatory). Read it there; a copy
here would be a second source of truth.

## How it works

- **Git-tracked on purpose — deliberately NOT in `.gitignore`.** Opening the
  project on another machine brings the context along, which is the whole point:
  you can *continue* from where you stopped.
- **Nothing here is source of truth.** The moment a document describes something
  that already exists, it moves to [`../docs/`](../docs/) and the permanent
  record of *when* is [`../CHANGELOG.md`](../CHANGELOG.md).
- **A finished item leaves — and *finished* means the thing exists.** It is
  deleted here, not ticked off; the permanent record of completion is the
  changelog. A queue holding an already-done item costs more than an incomplete
  queue: it makes the next session redo work.
- **Nothing leaves for any other reason.** Not length, not language, not a
  session ending, not an agent who would have written it differently. **To
  produce an item is to make the thing exist**, and deleting the document is the
  last step of the commit that carries the work — never a step of its own.
- **If an item needs half a page to describe something that already exists**, it
  is in the wrong place. Write it in
  `../docs/` and leave one line and a pointer here.
- **In a contradiction between this folder and a document in `../docs/`, the
  document wins.**
- The **Continue** IDE also uses this folder for its own configuration.

## 1. What is left here

<!-- One line per item. Delete a row when the item is done — do not tick it. -->

| Item | State | Who unblocks it |
|---|---|---|
| Acceptance on the other TVs — compare the exact firmware and webOS versions in the [runbook](../docs/runbook.md#webos-launcher) before each physical trial | Open | Owner |
| Verify that the first TV returns to CleanYourTV after a full system reboot. Standby and wake already passed. | Open | Owner |
| Decide how to customize the installed CleanYourTV Home: a theme, a fork, or an added mode. The owner's favorite visual reference is [marcreichel/apple-tv](../docs/references.md#marcreichelapple-tv-on-a-tv--what-is-missing). | Open | Owner |
| Real Plex acceptance — after the owner accepted folder-based grouping, verify playback, resume, recovery, and watched state on a second client using actual media. | Open | Owner with local Plex connection |

## 2. Where things went

<!-- When a document leaves for ../docs/, give it a row with a relative link.
     This is what keeps "it misleads whoever opens it" from becoming "nobody
     can find it". -->

| It was here | It is now at |
|---|---|
| First physical TV running CleanYourTV as Home | [webOS trial and runbook](../docs/runbook.md#webos-launcher) |

## 3. Pending decisions

| Decision | Whose | Note |
|---|---|---|
| _(nothing yet)_ | | |
