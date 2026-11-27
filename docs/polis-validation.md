# Polis validation for We Vote Rules

Hackathon question set (4 Dec): can Polis be the engine for We Vote Rules?

Upstream checked: `github.com/compdemocracy/polis`, commit `3cd2887` (25 Nov 2026), `VERSION` 2.47.2.
Checked on 27 Nov 2026.

## Q1. Is it free to download and fork?

**Yes.**

| Evidence | Where |
|---|---|
| Public repo cloned with plain `git clone`, no account or key needed | `git clone https://github.com/compdemocracy/polis.git` |
| Licence is GNU AGPL v3 | `LICENSE` lines 1-661 |
| Plus an "additional permission under section 7" | `LICENSE` lines 663-777 |
| Hosted pol.is is "free to use for nonprofits and government" | `README.md`, "Start here" section |
| Listed as a verified Digital Public Good | DPG badge in `README.md` |

What the section 7 addendum means: it only *adds* freedom. It lets you combine Polis
with a list of named Clojure/Java libraries (amazonica, incanter, nrepl and so on)
that might otherwise clash with AGPL. It takes nothing away.

What AGPL v3 means for We Vote Rules:
- You may use, copy, modify and run it, including commercially. No fee, no permission needed.
- If you **modify** Polis **and** let the public use it over a network, you must offer
  those users the source of your modified version, under AGPL. In practice that means
  keeping the fork public on GitHub.
- Separate software that only talks to Polis over its API or embed (for example a
  membership or verification system) is not automatically covered. Get a lawyer to
  confirm this split before building.
- The "Polis" and "pol.is" names are not licensed by AGPL. Don't brand a fork as
  "Polis" without asking. (Per the brief, talk to Miles before contacting the foundation.)

## Q2. Can it run many topics in parallel, across electorates and stages?

**Many topics: yes. Electorates and stages: not built in. We Vote Rules would build that layer.**

- Each topic is a separate **conversation**. One install hosts any number of them, and
  each has its own ID, URL, statements, votes and report.
- Scaling: `docs/scaling.md`. A single server is fine for "a few hundred participants".
  For more, run several server replicas (`docker compose up --scale server=N`) and give
  the math worker more cores and RAM. Thousands of comments × tens of thousands of
  participants "may need dozens of GB of RAM".
- Not built in: electorates, stages, membership. These exist as **building blocks only**
  (`docs/conversation-setup.md`):
  - `xid` (external ID): your own system passes a participant ID into Polis.
  - `use_xid_whitelist` / `xid_required`: only allow-listed external IDs may join, vote
    or comment in a conversation. So "one conversation per electorate, allow-list =
    verified voters in that electorate" is possible, but We Vote Rules owns the
    verification.
  - Invitations ("treevite"): invite-only conversations, sent in waves.
  - `is_active`: open/close a conversation. This could model a "stage" ending.
  - Participant metadata questions, which can be used to break results down later.
- A "stage" (for example, topic selection → deliberation → hurdle) would be a sequence of
  conversations driven by We Vote Rules' own app.

## Q3. Any restraints?

1. **It is opinion mapping, not binding voting.** People agree, disagree or pass on short
   statements; Polis clusters opinion groups and highlights consensus. It is not a ballot.
   Confirm with Miles early what he means by "vote".
2. **Identity is weak by default.** Anonymous participation is normal. External-ID
   allow-lists exist, but the docs say an XID is "a public string", not proof of identity.
   Real identity verification has to come from outside Polis.
3. **Some settings in the database are not enforced.** For example `auth_needed_to_vote`
   and `auth_needed_to_write` are parsed but ignored, and `spam_filter` has no consumer
   (`docs/conversation-setup.md`). Don't promise features based on settings names.
4. **Self-hosting is real ops work.** About 10 Docker services (Node API, Python math
   engine, Postgres, nginx, file server, plus local AWS emulators in dev). Production
   needs a domain, SSL, an OIDC login provider, backups and upgrades
   (`docs/ssl.md`, `docs/configuration.md`, `docs/self-hosting-upgrades.md`). It can't
   run on static or serverless hosts.
5. **AGPL source obligation** if you run a modified version publicly (see Q1).
6. **Hosting cost.** The software is free, but servers aren't. The math worker is the
   memory-hungry part.
7. **Dependence on upstream.** A small nonprofit maintains Polis. The project is very
   active (commits this week), but plan to track upstream upgrades.

## Self-hosted test run

_In progress. See below._
