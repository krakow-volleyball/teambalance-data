# teambalance-data

The database for [teambalance](https://github.com/ososevych/teambalance) — recreational volleyball
team balancing by player rating. App: **https://ososevych.github.io/teambalance/**

| File | What it is |
| --- | --- |
| `db.json` | The whole database: the pool of players and every session with its lineups and sets. |
| `avatars.json` | Player photos, kept separate so they are never re-uploaded on every write. Currently empty. |
| `diagnostics.json` | Scratch file for the app's write-path self-check. Not real data. |

There is no server. The app runs in your browser and writes straight to this repo through the
GitHub Contents API, so **a write token is the only credential that exists** — there are no
accounts and no passwords.

Ratings are not stored. Every rating, star band and counter is derived by replaying the log of
recorded sets on load, so correcting a mistyped score re-settles the whole history
([ADR 0002](https://github.com/ososevych/teambalance/blob/main/docs/adr/0002-ratings-are-derived-not-stored.md)).

## Becoming an organizer

An **organizer** is someone who operates the app: starts a session, records sets, rebalances
teams, ends the session. The glossary calls it *organizer* rather than admin or host, because
there is no permission system behind the word — it is simply whoever holds a write token.

### Before you start

You must be a **member** of the `krakow-volleyball` org with Write on this repo. Ask an existing
organizer to invite you via **People → Invite member**.

Member, not outside collaborator — this is not a formality. A fine-grained token can only reach
repos owned by its resource owner, and someone who is merely a collaborator cannot use one at
all. If you were added as an outside collaborator, step 2 below will not list this repo.

### Mint your token

1. GitHub → **Settings → Developer settings → Personal access tokens → Fine-grained tokens →
   Generate new token**.
2. **Resource owner: `krakow-volleyball`.** Everything hinges on this. If you leave it set to your
   own account, this repo will not appear in the next step.
3. **Repository access → Only select repositories →** `teambalance-data`.
4. **Permissions → Repository permissions → Contents → Read and write.** Nothing else. Do not add
   Administration, Actions or Workflows.
5. **Expiry: 1 year**, and set a calendar reminder a week before it dies. 90 days guarantees a
   token expiring mid-season, and it will be discovered on a Sunday at the hall.
6. Generate, then **save the token in your password manager before you leave the page** — GitHub
   shows it exactly once, and the password manager is the recovery plan for when your phone
   forgets it.

### Connect

Open the app on your phone, paste the token, tap **Connect**. It is stored in that browser's
`localStorage` and goes nowhere except to GitHub. Pasting it again on another device is fine.

Get your own token rather than sharing one. Every write becomes a commit authored by whoever made
it, so per-person tokens make this repo's history a record of who recorded what — and revoking
yours then affects nobody else.

## Running a session

**One organizer drives a session.** Two at the same time is safe but useless: every write carries
the file's blob `sha` as a precondition, so the second person's save is *refused as a conflict*
rather than silently overwriting. Nothing is lost, but the app will tell you nothing was saved.
Agree who has the phone before the first set.

The flow is: start the session → mark who turned up → generate a lineup → record each set's score
→ rebalance if one side is running away with it → **end the session**. Ending it matters: that is
the boundary at which star bands are evaluated.

## House rules

- **There are no roles.** Any write token can delete a session or a set. Nothing in GitHub will
  stop you, so the second tap on a confirm is the only guard there is.
- **Git history is the undo.** Every write is a commit. A bad score, a wrongly deleted
  session — all of it is recoverable from this repo's history.
- **Hand-fixing `db.json` from github.com is allowed and intended**, including from a phone. The
  one rule: it must stay valid JSON, because the app refuses to load a document it cannot parse
  and says so rather than appearing empty.
- **Do not add photos to `avatars.json` without asking.** Publishing ~19 identifiable faces was
  explicitly refused, and it is a live hazard now that this repo is becoming public.
- **Adding any third-party script to the app is a security decision, not a convenience**, because
  `localStorage` is readable by injected script and that is where every organizer's token sits.
- **If a token leaks or a phone is lost:** revoke it in GitHub → Settings → Developer settings.
  Revoking one organizer's token does not disturb anyone else's.

## This repo is becoming public

Exact ratings are shown to players on a public dashboard
([ADR 0003](https://github.com/ososevych/teambalance/blob/main/docs/adr/0003-ratings-are-public.md)),
and because the rating formula is already published, publishing the set log publishes the exact
ratings by construction. There is no separate player-safe document.

The practical consequence for an organizer: **anything committed here is published permanently.**
A public repo exposes its entire git history, so "delete it later" is not available. Think before
adding a field, a note or a photo that was not already meant for everyone to read.
