# Task-first UI

Since 1.0.0 the app is organised around **tasks, not Graph endpoints**. This page
explains what that means in practice and how to move around.

## The idea

An operator does not open the app because they want to call
`POST /teams/{id}/channels/{id}/members`. They open it because a ticket says
"add Bell to the private channel of the Finance team". The old layout (one tab
per Graph resource, a toolbar with drawers named "Membership") made you translate
the ticket into the API's vocabulary first. The task-first layout removes that
step: every page shows **the jobs it can do**, named the way a ticket would name
them, and the raw data view is one click away instead of being the whole screen.

Two entry points:

- **The page** — pick Users, Teams, Intune… from the sidebar and see a grid of
  tiles, one per job.
- **The palette (Ctrl+K)** — describe the task in your own words and land on the
  exact tile that does it, on whatever page it lives.

![Teams page — action tiles](https://raw.githubusercontent.com/Nemu-x/SwissKnife-for-MS-Graph/main/docs/screenshots/teams.png)

## How a page is organised

Every action page (Users, Teams, Groups, Licensing, Admin roles, Chats, Mail,
Files, Intune, Devices, Audit, Security, Reports, Cleanup, Offboarding,
Bulk / CSV, Playbooks…) is built from the same parts:

| Part | What it is |
| --- | --- |
| **Tile** | One job: an icon, a label ("Add to a private channel") and a **hint** — one line, in the operator's words, saying what the job does. Destructive jobs (wipe, delete, remove role) are marked in red. |
| **Inline expansion** | Clicking a tile opens its form **in place**, right under the tile's row. Nothing navigates away; the other tiles stay visible above. Close with the X or click the tile again. |
| **Graph caveat note** | Beside the form (to the right on wide windows, below on narrow ones) the page spells out the Graph rules that will bite you: a private channel only accepts existing team members, dynamic and Exchange-managed groups cannot be changed through Graph, removing the last license deletes the mailbox after ~30 days. The note is per tile, so you only read the rules relevant to the job you are doing. |
| **Per-tile last result** | After a run, the tile shows what happened ("added · 14:32", or the error) and keeps showing it until the next run. Toasts vanish in five seconds; this does not. |
| **Search box** | Pages that need a subject first (Users, Groups…) have a search field above the tiles. |
| **Header** | Page title, a live "working on…" line while something is in flight (visible in every view mode), **Clear result**, and the view switch. |
| **Data pane** | The result of whatever you ran: master-detail table, JSON, tree; CSV export. Unchanged from before — it is just no longer the first thing you see. |

Some tiles have no form at all (e.g. "List Entra devices") — clicking them runs
the job directly and the result lands in the data pane.

## Actions / Both / Data

Top-right of every action page there is a three-way switch:

- **Actions** — tiles take the whole page; the data pane is hidden.
- **Both** (default) — tiles on top, the data pane below once there is something
  to show. Until the first result arrives the tiles take the full height, so you
  are never looking at an empty table.
- **Data** — the result pane leads, tiles are hidden. Handy when you are
  browsing a long listing.

The choice is **remembered per page** (in the app's local storage), so Audit
can stay on Data while Users stays on Actions.

**Clear result** (header) drops the current result and returns to the tiles.

## Ctrl+K — the task palette

![Task palette](https://raw.githubusercontent.com/Nemu-x/SwissKnife-for-MS-Graph/main/docs/screenshots/palette.png)

Press **Ctrl+K** anywhere (or the "What do you need to do?" button). Type a few
words; the list narrows to matching tasks grouped as People · Access & licenses
· Collaboration · Devices · Reports & diagnostics. Enter opens the page and
expands the right tile; ↑↓ move; Ctrl+K toggles the palette closed again.

What you should know:

- **About 60 tasks** are registered, each with a plain-language label ("Sign a
  user out everywhere", "Find secrets and certificates about to expire") — see
  `app/frontend/src/lib/tasks.ts` for the list.
- **Search works in English and Russian at the same time**, regardless of the UI
  language. Every task carries hidden keywords in both languages, so "канал",
  "same access", "пароль", "wipe", "уволенного" all resolve. You do not need to
  guess the app's own wording.
- **Write tasks are flagged in read-only mode.** When the global read-only switch
  is on, tasks that would change the tenant show a lock icon in the palette and
  on their tiles. They still open, so you can look at the form, but the Go
  backend refuses the write.
- **Before you connect** the palette shows only the tasks that make sense
  without a tenant (Connect, Settings…) and says so.

## Flagship example: the Access mirror

![Access mirror](https://raw.githubusercontent.com/Nemu-x/SwissKnife-for-MS-Graph/main/docs/screenshots/access-mirror.png)

"Give Bell the same access Whitfield has" is the ticket the task-first design
was built around. In the old layout it was six pages of copying by hand. Now:

1. Ctrl+K → type "same access" (or "как у", "mirror", "clone") → Enter. The
   Users page opens with the **Give someone the same access as another user**
   tile expanded.
2. Pick the source and the target by name.
3. The app reads both people's **groups, admin roles, teams, private and shared
   channels and licenses** and shows the difference — including what only the
   *target* has, so you notice when someone carries access nobody else does.
4. Type the target's name to confirm; only the missing items are granted.

The caveat note beside the form states the rules up front: the copy is
**additive only** (nothing is ever removed from the target), private channels
bring their team along, dynamic and Exchange-managed groups are reported as
failed steps with the reason instead of being skipped silently. The run is
journalled in Run history and the local audit log.

A read-only sibling tile, **Compare two people's access**, does steps 1–3
without granting anything.

## Explorer

**Explorer** (under Dashboard in the sidebar, or *Browse objects* in Ctrl+K) starts from the
object instead of the task: search users, groups or teams, pick one, and the actions that take
it are listed. Opening one lands on its page with the panel open and the object already filled in.

## Other pages worth a look

- **Audit** — "why can this person not sign in?" is a tile: one user's sign-ins,
  failures first, with the Entra error behind each row.
  ![Audit](https://raw.githubusercontent.com/Nemu-x/SwissKnife-for-MS-Graph/main/docs/screenshots/audit.png)
- **Playbooks** — onboarding and offboarding are two tiles; the report of one run
  no longer disappears when you look at the other. See [Offboarding](Offboarding).
  ![Playbooks](https://raw.githubusercontent.com/Nemu-x/SwissKnife-for-MS-Graph/main/docs/screenshots/playbooks.png)
- **Security** — a Conditional Access policy is rendered as facts (who it hits,
  what it demands), raw JSON folded away.
- **Users** — 15 tiles, from "Find a user" to "Issue a Temporary Access Pass".
  ![Users](https://raw.githubusercontent.com/Nemu-x/SwissKnife-for-MS-Graph/main/docs/screenshots/users.png)

## For contributors

The layout is one component, `TaskPage` (`app/frontend/src/components/TaskPage.tsx`).
A page passes it a list of `TaskAction`s — `label`, `hint`, optional `note`
(the Graph caveats), optional `panel` (the form), `write` flag, `variant`
(`danger` for destructive jobs) — plus the result node and a per-action
status map. Adding a new job means adding a tile there and a row in
`tasks.ts` with EN+RU keywords so Ctrl+K can reach it. Design notes live in
ADR-007 in the maintainer's architecture folder.
