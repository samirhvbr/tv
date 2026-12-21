# Changelog

Entries in the commit-message format (`version - short description in English`,
see [docs/versioning.md](docs/versioning.md)), newest first. **Each `##` heading
is literally the commit subject** — the entry is written *before* the commit, so
the sentence that lands in `git log` is one that was weighed rather than
improvised at `git commit` time.

Bodies are narrative: what changed, why, and what was measured. This file is
never rewritten.

## 0.1.12 - Update hls.js, Playwright and setup-node from the open Dependabot PRs

This incorporates Dependabot PRs #3, #5 and #7 in one change. hls.js moves from
1.7.4 to 1.7.5, and it is the only update here that reaches the prototype's
runtime. The browser loads public/vendor/hls.min.js, which
tools/vendor-hls.mjs now copies unchanged from the 1.7.5 npm package (SHA-256
99a4302fc2142d36c221ab34a88a0804efe1f4670b4420da8e2a712f4f77d85a). That copy
is why Dependabot's own branch failed the prototype check: it moved
package.json and the lockfile but left the tracked bundle at 1.7.4, and the
vendor check refuses a bundle that differs from the pinned package. The same
check fails locally before the copy and passes after it. The patch release
fixes live and Low-Latency HLS, fMP4 seek timing, subtitle loading after a
failed segment, and EME session teardown on LG webOS. Of its two noted behavior
changes, EME teardown does not reach this player, which sets only
enableWorker: false and leaves EME off; the other only adds a space at CEA-608
mid-row style codes, if a stream carries such captions. NOTICE and
docs/browser-prototype.md now name 1.7.5, and the upstream license text in
public/vendor/hls-LICENSE.txt is unchanged. The development-only Playwright
test runner moves from 1.65.1 to 1.66.1, which bundles Chrome for Testing
161.0.8219.4; the specs use none of 1.66's new retry options. The prototype
workflow uses setup-node 7.2.0, still pinned by the full SHA of its v7.2.0 tag,
with Node 22, npm's lockfile cache and read-only permissions unchanged.
package.json and the lockfile are the union of the Dependabot branches, line
for line, and npm 10.9.8 on Node 22 rewrites nothing in that lockfile. A local
run on Node 22.23.2 passed the hls.js vendor check, the 32 Node checks and the
20 Chromium checks, including the two that decode HLS through the bundle.

## 0.1.11 - Document the first webOS launcher deployment

Record the first physical TV trial and the procedure for evaluating another
unit. The owner started with firmware 03.53.45, retained existing root through
the upgrade to 03.60.96, and updated Homebrew Channel from 0.7.3 to 0.8.0.
CleanYourTV service 1.6.34 and launcher 1.5.27 finished setup after switching
to the alternate mounting method. The owner checked Plex app launch and Home
return, HDMI 1 picture and sound, and standby and wake. Record when a reboot
is needed, how to recover LG's Home, and which results still need a test. This
is a documentation change based on the physical trial. It changes no runtime
behavior and publishes no raw TV logs or device identifiers.

## 0.1.10 - Update the Playwright test runner to 1.65.1

The browser acceptance checks run on Playwright 1.65.1, still pinned exactly in
package.json and the lockfile. Playwright is a development-only test runner:
the prototype's runtime has no npm dependency and nothing here is deployed, so
this changes only how the checks run, not what the gateway serves. The patch
release carries two upstream regression fixes, one for decorated classes with
static fields under useDefineForClassFields: false and one for test locations
reported a column off under Bun 1.4.4 and later. Neither reaches this
repository: the specs are plain .mjs files run by Node, with no TypeScript,
decorators or Bun. The bundled Chromium is Chrome for Testing 159.0.8154.6.
Dependabot's prototype check passed on its branch, and a local run on Node 22
against that Chromium build repeated it: the hls.js vendor check, the 32 Node
checks and the 20 Chromium checks all passed. This incorporates Dependabot
PR #2, whose branch was already current with master.

## 0.1.9 - Update the Node setup action to 7.1.0

The prototype workflow uses the reviewed setup-node 7.1.0 commit, still pinned
by its full SHA. The workflow keeps Node 22, npm's lockfile cache and read-only
repository permissions. The action itself runs on Node 24 on GitHub's hosted
runner; this does not change the prototype's runtime. This incorporates
Dependabot PR #1 after bringing its branch up to the current master.

## 0.1.8 - connect Plex reliably from the local connection form

The owner reported submitting the server URL and token without an error while
the prototype stayed in demonstration mode. Two isolated reproductions exposed
form defects: the button style overrode HTML's hidden attribute, leaving the
demo-disconnect action visible and reachable by Tab then Enter; and an address
without a URL scheme failed native validation before the submit handler could
show an application error. Hidden controls now stay hidden, the form accepts
host:port addresses, and success requires a confirmed Plex connection rather
than an unverified successful HTTP response. Four regression cases failed on
the unchanged assets; the full suite of 20 Chromium checks passed after the
fix, and all six connection-specific checks passed again after tightening token
cleanup. The 32 Node checks also passed. Invalid credentials and inconsistent
connection confirmations stay visible as errors instead of announcing success.
This updates browser assets without restarting the owner's running gateway or
disclosing its token; a real connection still requires local credential entry.

## 0.1.7 - recover interrupted playback without reloading the library

The player detects prolonged playback stalls, bounds automatic recovery, and
offers an explicit retry that replaces only the media session while preserving
the current position and playback intent. Retired media sessions are released
without rewriting the timeline. A visible error remains when recovery cannot
complete; an interrupted network or unsupported format is not claimed fixed.
The 14 Chromium browser checks passed, including actual MP4 and HLS decoding,
bounded automatic attempts, manual resume, an interrupted HTTP stream,
connection changes and unchanged document identity. The 32 Node checks also
passed, including session retirement and watchdog exclusions. These synthetic
failures do not diagnose the owner's intermittent Plex Web freeze.

## 0.1.7 - group Other Videos into series and seasons from existing folders

The owner connected a real Plex server whose series libraries use Other Videos,
so the original TV-library-only adapter returned no catalog. The gateway now
builds a local hierarchy from existing folder paths and season/episode markers.
Virtual parents never become Plex metadata identifiers: playback and watch
state continue to use each original video ratingKey. No server file is renamed,
moved or edited, and the gateway does not change Plex library settings or
metadata. Ambiguous content remains separated rather than silently merged.
ADR-004 records this explicit change of scope. The 32 Node checks passed,
including ten folder/catalog cases for release folders, Windows paths, ambiguous
roots, omitted zero-state fields, pagination, cache expiry, stale responses and
removed seasons. The 14 Chromium checks passed; after the final state-refresh
change, the affected Other Videos browser check passed again. Real Plex
authentication was confirmed on 0.1.6, but folder acceptance and actual-media
playback on the owner's server await local reconnection after the gateway
restart. No private address, token, inventory or screenshot is published.

## 0.1.6 - build the Plex browser library with live playback progress

The Portuguese interface now presents series, seasons and episodes with
clickable ancestors and explicit parent actions. Browser Back/Forward, keyboard
navigation, focus and scroll are preserved; search and watched filters work at
each level. A native MP4 player and the locally pinned Apache-licensed hls.js
bundle play through the gateway. Pause, seek and normal exit report progress;
finishing an episode saves its state and returns to the same season. Failed
final saves remain visible and retryable. Notifications update other open tabs
without reloading the document, and the UI indicates a stale connection instead
of silently claiming that old progress is current. Connection changes discard
old playback safely. Credentials are cleared from the connection form and are
never stored in browser storage.

The demo contains three shows and an original 18-second synthetic video, with
tracked HLS fixtures generated from that video. All artwork is original SVG.
The 19 Node tests and nine Chromium browser checks passed locally on macOS with
Node 26.8.1, including real MP4 decoding, HLS segment decoding through the Plex
adapter fixture, final-position resume, cross-tab updates, explicit parent and
history navigation, failed-save retry, desktop/mobile layout and keyboard
focus/scroll restoration. A hosted GitHub workflow runs the same tests and
checks the vendor bundle against its exact npm package. These fixtures are not
an owner-server test: the real Plex endpoint/token, real library identification,
codec/subtitle acceptance and physical TV deployment remain unverified. Abrupt
browser termination only has best-effort final reporting. Setup, boundaries
and pending acceptance are recorded in the README, runbook and browser guide.

## 0.1.6 - add a local Plex gateway for the browser prototype

The owner requested an independent browser client after Plex Web made it hard
to move between seasons and required a reload to show watched state. A
loopback-only Node gateway now exposes typed series, season, episode, artwork,
playback and timeline routes. Plex tokens stay in gateway memory or ignored
local configuration; range responses and HLS manifests use local URLs. A
connection generation and per-playback session prevent an old tab from writing
progress into a different server after reconnecting. The gateway serializes
mutations, observes changes in visited seasons, paginates catalog responses and
cleans up conversion sessions on normal stop or disconnect. ADR-002 records the
browser scope and deliberate fixed-target LAN exception; ADR-003 records the
reproducible dependency and test-artifact ignore rules. Physical TV installation
remains separate under ADR-001.

The 15 gateway HTTP tests passed against fake Plex servers, covering hierarchy,
timelines, watched thresholds, Range and HLS routing, stale connections, parallel
playback sessions, pagination, credentials, origin/CSRF restrictions and upstream
failures. No owner token or endpoint was provided, so this does not establish
acceptance against the owner's Plex or a television.

## 0.1.3 - versioning.md's bump criteria are this project's, as CLAUDE.md already had them

0.1.0 replaced the skeleton's generic Z and Y examples in `CLAUDE.md` and
`AGENTS.md` but left them in `docs/versioning.md`, so two documents answered the
same question differently. The second review caught it. The table now says what
the twins say.

## 0.1.3 - the first target TV is the owner's 43UP7500PSF

The owner named the TV everything is built and measured against first: an LG
43UP7500PSF, a 2021 model on webOS 6.x with Chromium 79 and a conventional
remote, on firmware 03.53.45 as LG's support page lists it. `CLAUDE.md` and
`AGENTS.md` carry it where an agent reads first; the queue's row about target
TVs now asks only for the other ones, and the route row records Developer Mode
as the proposal waiting on the owner.

## 0.1.5 - ADR-001: root the first target, build on cleanyourtv-WebOS

The owner picked a side of the choice 0.1.4 reopened, and accepted the risk
for this specific TV in his own words. ADR-001 records the decision, its
context and its consequences — most notably that LG's Home is replaced
outright rather than reached alongside it, which turns "our own layout" into a
customization of cleanyourtv-WebOS once it's installed, not a separate app.
The queue's route row is produced and removed; a new row tracks getting the
physical TV rooted and running it, which is the owner's act, against his own
README references, not this repository's to script or walk through.

## 0.1.4 - correction: root is open on the first target's firmware, not closed

0.1.3 concluded root was "very likely closed" on firmware 03.53.45, inferred
from two exploits' patch histories without checking a tool built for exactly
this question. The owner checked CanI.RootMy.TV: 03.53.45 is itself SlopBro's
latest known rootable version for this model. `docs/references.md` now says so,
with the correction left visible rather than silently fixed, and adds SlopBro
to the table. The route decision in the queue reopens as a genuine two-way
choice — Developer Mode or root — instead of one with root foreclosed; nothing
was installed or run against the TV.

## 0.1.3 - the references say how each fact was checked, and bring in LG's own documentation

A second review of the page asked for it, rightly: a claim copied from a README
and a claim we read in the code were written the same way. Every row now carries
its evidence — *documented*, *code read*, or *tested*, and nothing is tested yet.
The page gains LG's own statements that bound the project — Chromium 79 on
webOS 6, five-way navigation required of every app, Developer Mode uninstalling
its apps when it is disabled, no API to start an app at power-on — and
lasharor/cleanyourtv-WebOS, the launcher that replaces LG's Home but needs a
rooted TV. On the first target that root is very likely closed: firmware
03.53.45 is newer than every build the published exploits are known to reach.

## 0.1.2 - lechium/tvOSSettingsViewAuto joins the references, as a menu pattern rather than widgets

The owner sent it as the project that managed to put widgets on the screen. Read
closely — the README, the code and its screenshot — it is a 2016 tvOS settings
screen: a list on the right and a preview on the left that follows the focus.
Its *Weather* row shows a static icon and sample metadata; nothing on it is live.
The page now says so, and points at Free My TV's drawer as the reference that
does show live weather and prices on an LG TV.

## 0.1.1 - the references studied so far, and what each one can give an LG app

The owner sent the Instagram reel that started this, and three repositories:
two Apple TV-style layouts and an Android TV navigation bar. Following the reel
led to the two projects it was talking about. `docs/references.md` records what
each one is, whether it can run on an LG TV, its license, and what this project
can take from it — with the two that matter most worked out: Free My TV, which
already ships an ad-free home screen to LG through Developer Mode without root,
and marcreichel/apple-tv, the owner's favourite look, which is plain HTML, CSS
and JavaScript and therefore the same technology a webOS app is made of.

The references row leaves the queue because the thing exists now; the route and
the layout rows point at the page. Nothing was installed or run against a TV.

## 0.1.0 - initial documentation structure

First commit of tv: our own home-screen layout and operating-system customization for smart TVs, starting with LG (webOS). The repository holds
documents only — the route on LG and the stack are open questions in the queue,
and the code starts once they are answered.

The documentation skeleton comes from the fleet standard at
[samirhvbr/repodocs](https://github.com/samirhvbr/repodocs) — the norm itself
lives there and is **not** copied into this repository, so there is one place to
change it.
