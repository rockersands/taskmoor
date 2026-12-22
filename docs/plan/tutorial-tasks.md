# The tutorial for every part of the tool, with its clean-up (T-342, T-343)

Designed on 2026-12-22 from the user's request of that day (by voice): a lesson for each part of
the tool, taken one at a time or all together, interactive, making real things, and everything
made for the lesson deleted at the end. It extends ADR-115.

**Decided** (Claude, 2026-12-22, under the user's delegation of 2026-11-22; the user may change
any of them):

1. Every signed-in person may have one private practice track, even if they cannot make tracks.
2. Deleting the practice track is for good: it holds only practice content.
3. Everything made for a lesson is ticked for deletion, except four kinds, which show their
   reason: made in a real track, a person who may be real, something other people have used, and
   something the server would refuse.
4. Forgotten practice tracks are not removed on their own; a reminder shows instead.

Read from the code of wave 33; nothing was run. Routes are under `/api/v1`. "tickets.ts:2580" means `apps/server/src/routes/tickets.ts` line 2580.

## 0. Summary

**Recommendation: a mix.**
- **Practice track.** The server makes one private practice track per person, with a running sprint and sample tickets. Every lesson that works inside a track uses it. One deletion removes nearly everything.
- **Server-kept list.** Things made outside a track (dashboard, saved search, plan, workflow, person, group, token and so on) are recorded on the server as they are made.
- **One "Delete what I made" screen** shows both.

**Findings that shaped this:**

| # | Finding | Where |
|---|---|---|
| 1 | **Members cannot delete tickets.** `delete_tickets` is given only to Administrators in the default policy, so a list-only clean-up fails for the most common learner. | `packages/db/src/migrations/0004_authorization.ts` |
| 2 | **The web app has no delete control for a ticket, release, sprint or saved search.** The current text "open the ticket to delete it" is untrue. I found no client call for any of the four. | `apps/web/src` clients |
| 3 | **"Boards and sprints" cannot be finished in order on a fresh track.** A Scrum board shows only the running sprint's tickets, so "Move a card" comes before there are any. A Kanban track has no backlog. | `steps.ts`, `boards.emptyScrumBody` |
| 4 | **The new-track form defaults to "Blank"**, whose first board is Kanban. A learner who follows lesson 1 then cannot do the sprint lesson. | `NewTrackForm.tsx`, `tracks/templates.ts` |
| 5 | **Today's lessons touch real work.** A Member can start a real team's sprint. The workflow lesson switches a real track's workflow map, which can move live tickets to other statuses. | `steps.ts` |
| 6 | **CSV import asks for a JSON column mapping in a text box**, with no example. | `ImportWizard.tsx` |
| 7 | Only site and configuration administrators can delete a track. Someone allowed to make a local-mode track cannot delete it. | tracks.ts:357, 1229 |

**Check first:** `COORDINATION.md` (2026-11-23) reserves migration **0114** for wave 32. Wave 32 needed no migration, so 0114 is free.

---

## 1. Coverage

### 1.1 Gap list

| Area | Who | Today | Decision |
|---|---|---|---|
| Inbox, following, notification settings | Everyone | None | **Section `inbox`** |
| Ticket in depth: fields, status, checklist, subticket, link, time, history, keys | Everyone | Comment and file only | **Section `ticket`** |
| Account, appearance, security, sessions | Everyone | None | **Section `account`** (looks at two-factor, never turns it on) |
| Command palette | Everyone | None | Step in `search` |
| List, calendar, timeline | Everyone | None | **Section `views`** |
| AI: ask, draft, summary | Everyone, only when AI is on | None | **Section `ai`**, shown by `GET /ai/features` (ai.ts:352) |
| Sprints apart from boards | Everyone | Mixed and broken | **Split into `boards` and `sprints`** |
| Reports and statistics | Everyone | None | Step in `sprints` (sprint report) and in `dashboards` (Statistics) |
| Outcomes | Everyone | None | **Section `outcomes`** |
| Plans across tracks | Everyone | None | **Section `plans`**. Capacity, baselines, Grid, program boards and cross-track releases stay in the manual: too deep for 6 minutes |
| Making and running a track, roles, areas | May make a track | Mixed into lesson 1 | **Section `newTrack`** |
| Ticket templates | Runs a track | None | **Section `templates`** |
| Fields | Runs a track | None | **Section `fields`**. Layouts and configuration sets: a pointer at its end |
| Permissions, visibility levels, explainer | Site and configuration administrators | None | **Section `permissions`** |
| API tokens, webhooks, MCP | Site administrators | None | **Section `connections`** |
| Trash, backups, system status, audit log | Site administrators | None | **Section `care`** |
| Track summary layout, files tab, track groups, format rules, cloning, voting, bulk changes | Everyone | None | Nothing: found by use, in the manual |
| Workflow guards, checks and effects (the nearest thing to automation; there are no separate automation rules) | Configuration administrators | None | One sentence at the end of `workflows` |
| Ticket types, priorities, close reasons, labels, type sets, notification policies | Configuration administrators | None | Nothing: they change every track |
| Teams | Site administrators | None | One sentence in `admin` |
| Single sign-on, LDAP, SCIM, network access, security policy, registered frontends | Site administrators | None | **Nothing on purpose:** they need an outside system or can lock people out |
| AI settings, limits, usage; email; guardrails | Site administrators | None | Nothing: they need a secret key or are read-only numbers |
| Invitations | Track managers | None | A sentence in `newTrack`: they send real email |

### 1.2 Learning path

| Group | Sections in order (minutes) |
|---|---|
| **Basics** | `tracks` Tracks and tickets (4), `ticket` Everything in a ticket (7), `inbox` Inbox and notifications (4), `account` Your account (3) |
| **Everyday work** | `search` (4), `boards` Boards (3), `views` List, calendar and timeline (5), `ai` AI help (4) |
| **Planning** | `sprints` (5), `releases` (3), `outcomes` (3), `dashboards` Dashboards and statistics (5), `plans` (6) |
| **Managing a track** | `newTrack` Make and run a track (5), `templates` (4), `fields` (5), `workflows` (7), `permissions` (5) |
| **Running the site** | `admin` People and groups (5), `import` (5), `connections` (5), `care` (4) |

A member's whole tour is about 52 minutes, or 56 with AI. A site administrator's is about 101.

**Choices offered** in the first-run panel and in Settings, Tutorials:
1. **The basics** (about 18 minutes, preselected)
2. **The whole tour** (every section this person may take, in path order)
3. **Pick for myself** (today's cards, under group headings)

A tour can stop at any section. Queued sections are saved on the server with a new state, `queued`, so "Continue the tour (6 left)" works on another device.

---

## 2. Clean-up

### 2.1 Practice track

**What it is:** a local-mode Scrum track. Local mode means it owns its access policy, type set, workflow map, fields and visibility policies, and those go when it is purged.

**Who gets one:** everyone signed in, even without the right to make tracks. It cannot become a way around that rule:
- One live practice track per person, enforced by a unique index.
- Its access policy is a copy of the default with every grant removed except those to a role or to the track owner. Without that, a site whose default policy lets everyone browse would show it to all.
- Giving anyone else a role in it needs the right to make tracks. Otherwise 403 `practice_track`, checked in authz.ts:858.

**What it holds:** a running "Practice sprint" with 5 tickets, 3 more in the backlog, dates spread around today, and one ticket assigned by the system. That assignment puts something in the learner's inbox. Texts come from the web catalogue in the request body, so they are in the learner's language.

**Key:** the first free of `LEARN`, `LEARN2`, and so on.

**Deletion:** for good, at once. The trash would keep the key taken, keep statuses "in use", and block deleting the lesson's workflow.

**Side effects to handle:**
- It must not make someone a track manager: exclude it from `managesTracks` (session.ts:48) and the `RUNS` query (`authz/person-roles.ts`). Otherwise members gain an Administration menu.
- No email about it: skip the email channel in `notifications/subscriber.ts`. The inbox still works.
- `GET /tracks` leaves out other people's practice tracks unless `practice=include`, which Administration, Tracks uses with a "Practice" badge.
- Site administrators can still find its tickets in search. Accept this and say so in the manual.

**What cannot live in it:** saved searches, dashboards, plans, shared workflows and their statuses, people, groups, tokens, webhooks, uploaded import files.

**Why not a practice track alone:** those eight kinds would be left behind. **Why not a list alone:** findings 1, 3, 5 and 7.

### 2.2 Learning what was made

**Record on the server, inside the same transaction as the change.** Every create route already calls `emit()` with the event type, the id and the person, and `RequestScope` already carries request facts to it.

1. The web app adds the header `taskmoor-tutorial: <section>` only when a request matches a `done` or `also` pattern of the **running, unpaused** section. Unrelated work in the same tab is not marked.
2. `registerRequestScope` stores the section, for browser sessions only, never API tokens.
3. `emit()` calls `recordMade(trx, context, event)` when the scope has a section. A small registry maps event type to kind, id and name. Things inside the practice track, or on a ticket already listed, are skipped because they go with it.

Compared with reading ids from answers in the browser, this:
- loses nothing if the tab closes
- works for 204 answers
- cannot be made up by the browser
- never touches the secrets in some bodies (a new person's activation link, a new API token)

Add `taskmoor-tutorial` to `ALLOWED_HEADERS` in `origins.ts` for split deployments.

### 2.3 Migration 0114 `tutorial_practice`

```sql
ALTER TABLE track ADD COLUMN practice_for integer REFERENCES app_user (id) ON DELETE SET NULL;
CREATE UNIQUE INDEX track_practice_idx ON track (practice_for)
  WHERE practice_for IS NOT NULL AND deleted_at IS NULL;
CREATE TABLE tutorial_item (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  workspace_id integer NOT NULL REFERENCES workspace (id) ON DELETE CASCADE,
  user_id integer NOT NULL REFERENCES app_user (id) ON DELETE CASCADE,
  section text NOT NULL, kind text NOT NULL,
  ref text NOT NULL,        -- id, or ids joined with ':' (group:user, track:role:group)
  label text NOT NULL,      -- name when made
  before jsonb,             -- only for a changed setting
  made_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (workspace_id, user_id, kind, ref));
-- tutorial_progress.state: also allow 'queued'
```

### 2.4 New routes

All are session-only: add them to `SESSION_ONLY_ROUTES`, use strict bodies, and act only on the caller's own things.

| Route | Does |
|---|---|
| `GET /account/tutorial` (extend) | Also returns `practiceTrack: {id,key,name} \| null` and `madeCount` |
| `POST /account/tutorial/practice-track` | Body `{name, sprintName, tickets: [{summary, description?, startInDays?, dueInDays?, inSprint, assigned?}] (1 to 12)}`. 201 with the track, or 200 with the one that exists. Emits the existing `track.created` |
| `DELETE /account/tutorial/practice-track` | Sets `deleted_at`, emits `track.deleted`, then calls `purgeTrack` (`trash/purge.ts`). 204, or 202 when unfinished; the hourly purge finishes tracks with `purge_started_at` |
| `GET /account/tutorial/items` | The list, checked against the database now |
| `DELETE /account/tutorial/items/:id` | "Keep this": forgets the record, deletes nothing. New event `tutorial.item_kept` |
| `DELETE /account/tutorial/tracks/:id` | A track made by hand in a lesson: owner only, only while nobody else has a role or content in it. Goes to the trash. Closes finding 7 |
| `DELETE /admin/imports/files/:name` | Missing today. Site administrators; refused while a run reads it. New audited event `import_file.deleted` |

One item from `GET items`:
```ts
{ id, section, kind, label, href: string|null, madeAt,
  outcome: 'forGood'|'trash'|'off'|'back',
  suggested: boolean,                     // ticked at first
  notes: { code: string; count?: number }[],
  blocked: { code: string; count?: number } | null }
```
Records whose thing is already gone are dropped on read.

### 2.5 How each kind is removed

The web app runs the ordinary routes one after another. Permissions, audit events and refusals are exactly the usual ones, and an interruption leaves the rest on the list. Order column: lower goes first.

| Order | Kind | Route (verified) | Result | Who may | Refusals to explain |
|---|---|---|---|---|---|
| 1 | Track's workflow map, put back | `PATCH /tracks/:id {workflowMapId: before}` (tracks.ts:753) | Back as it was | Site, configuration administrators | 409 `status_mapping_required`: link to the track's page |
| 2 | Webhook | `DELETE /webhooks/:id` (webhooks.ts:284) | For good | Site administrators | |
| 2 | API token | `DELETE /account/tokens/:id` (tokens.ts:173) | Revoked | Oneself | |
| 3 | Dashboard | `DELETE /dashboards/:id` (dashboards.ts:497) | For good | Owner or editor | 409 `is_default` |
| 3 | Plan | `DELETE /plans/:id` (plans.ts:893) | For good | Owner or editor | |
| 4 | Saved search | `DELETE /saved-searches/:id` (saved-searches.ts:471) | For good | Owner or editor | 409 `in_use` (boards). It leaves plans silently, so add a note |
| 5 | Role in a track | `DELETE /tracks/:id/roles/:roleId/(users\|groups)/:actorId` (authz.ts:930) | Taken back | Runs the track | 409 `last_track_admin` |
| 5 | Group membership | `DELETE /groups/:id/members/:userId` (groups.ts:336) | Taken back | Site administrators | Skip if the group goes |
| 6 | Comment, file, checklist, link, time entry on a ticket not in the list | comments.ts:664, attachments.ts:679, checklists.ts:351, links.ts:598, time.ts:600 | Gone | The author, or whoever may edit | 403 |
| 6 | Sprint outside the practice track | If active, `POST /sprints/:id/complete {moveTo:{type:'backlog'}}` (sprints.ts:612), then `DELETE /sprints/:id` (sprints.ts:656) | Removed; one that was started keeps its history | `manage_sprints` | 409 `sprint_active` |
| 6 | Release outside it | `DELETE /releases/:id?removeFromTickets=true` (releases.ts:873) | For good | Runs the track | |
| 7 | Ticket outside it | `DELETE /tickets/:id` (tickets.ts:2580) | Trash, with subtickets | `delete_tickets` | 403: "Ask someone who runs WEB" |
| 8 | **Practice track** | New route above | For good, with everything in it | The person | |
| 8 | Track made by hand | `DELETE /tracks/:id` (tracks.ts:1229), or the new owner route | Trash; key stays taken | See 2.4 | 409 `in_trash` |
| 9 | Template | `DELETE /ticket-templates/:id` (ticket-templates.ts:822) | For good | Runs the track, or administrators | |
| 9 | Field | `DELETE /fields/:id` (fields.ts:1039) | For good | As above | 409 `in_use`, `used_by_formula` |
| 9 | Visibility policy | `DELETE /visibility-policies/:id` (visibility.ts:521) | For good | As above | 409 `in_use`, `levels_in_use` |
| 10 | Workflow map | `DELETE /workflow-maps/:id` (workflow-maps.ts:649) | For good | Configuration administrators | 409 `workflow_map_in_use`, `default_map` |
| 11 | Workflow, all versions | `DELETE /workflows/:id` (workflows.ts:1179) | For good | Configuration administrators | 409 `workflow_in_use`, `default_workflow` |
| 12 | Status | `DELETE /statuses/:id` (workflows.ts:559) | For good | Configuration administrators | 409 `status_in_use`; tickets in the trash count too |
| 13 | Group | `DELETE /groups/:id` (groups.ts:266) | For good | Site administrators | Managed by a directory |
| 14 | Person | `POST /users/:id/erase {confirmEmail}` (personal-data.ts:195), or `POST /users/:id/deactivate` (users.ts:434) | See below | Site administrators | 409 `last_admin` |
| 15 | Uploaded import file | New route above | For good | Site administrators | |

**Kinds that cannot be deleted today:**
- **A person.** There is no delete route.
  - The lesson offers a made-up person at `@example.com`. Clean-up erases them: name and email go, and a "Former user N" line stays among deactivated people because the audit log refers to it. The screen says so.
  - If the person has signed in or has any other address, they may be a real colleague. The line is unticked and only offers to deactivate.
- **An import run.** The run stays as history, harmless and audited. Its tickets go with the practice track. For an import into another track, list what it created with `GET /admin/imports/:id/records?kind=ticket&outcome=created` (imports.ts:634) and offer one unticked line, "38 tickets from import 7", which trashes them one by one.

### 2.6 What the person sees

**At the end of a section or run:**
- More sections waiting: main button "Next: Boards (3 min)". A line says "Your practice things stay until the end."
- Last section: main button "Delete what I made", then "Keep it for now".

**The screen (a dialog, and a card in Settings, Tutorials):**
> **Delete what you made**
> These are the things you made in your lessons. Untick anything you want to keep.
> ☑ Practice track LEARN: 9 tickets, 2 sprints, 1 release. *Deleted for good.*
> ☑ Dashboard "My week". *Deleted for good.*
> ☐ Ticket WEB-41. *Goes to the trash for 30 days. You made this in WEB, not in your practice track.*
> **[Delete 2 things] [Keep everything] [Cancel]**

**Ticked at first, except four cases.** You asked for everything ticked. I recommend leaving these unticked, each with its reason:
- made in a real track
- a person who may be real
- something other people have used
- something the server would refuse

**"Other people depend on this" notes**, worked out by the server:
- tickets, comments, files or time by someone else
- other people holding a role
- shares or stars
- a saved search used by someone's plan
- group members the lesson did not add
- tracks using a map

**While it runs:** each line changes to Deleted, In the trash until (date), Name and email removed, Put back, or Not deleted with the reason and Try again. A 404 counts as done. At the end: "4 deleted, 1 kept, 1 could not be deleted."

**Undo:** trash lines offer Undo through `POST /tickets/:id/restore` (tickets.ts:2673) or `POST /tracks/:id/undelete` (tracks.ts:1265, administrators only). The rest say "for good" before the button is pressed.

**"Keep everything"** forgets the list. The practice track stays until deleted from Settings.

### 2.7 Skipped, paused, closed

| What happens | Result |
|---|---|
| Section skipped | Already-made things stay listed; the skip card also offers Delete what I made |
| Paused | Nothing is recorded while paused |
| Browser closed, other device, signed out | The list and practice track are on the server. Settings, Tutorials shows "Things from your lessons: 3"; Home's Getting started line shows the same count |
| Browser closed during clean-up | Finished lines are gone; the rest can be run again |
| Section done again | Uses the existing practice track, or makes a new one |
| Person erased | Their list goes (`PERSONAL_TABLES` in `privacy/erase.ts`); their practice track gets `deleted_at` and `purge_started_at`, so the next hourly purge removes it |

**Audit:** the existing delete events are recorded as usual. `tutorial.item_kept` joins `NOT_AUDITED`.

---

## 3. Making it easy for a first-time person

| Weakness today | Fix |
|---|---|
| Lessons depend on each other: boards needs a Scrum track with cards | Every section that needs one starts with "Get your practice track", skipped if it exists |
| Words never explained: track, ticket, backlog, sprint, workflow map, query, dry run, CSV, role, key | One plain sentence at first use, plus a "Words" link to `docs/manual/concepts.md` content in a `HelpTip` |
| Empty fields: what name? which file? | "Fill it in for me" on the card (3.1) |
| "Do it on the page and the tutorial moves on by itself. Next skips ahead; Escape pauses." is three ideas at once | "Your turn. I'll move on when it's done." The keys move to a small hint |
| No reaction when a step succeeds | A one-second "Done" tick before the next step |
| No "what you learned" | Three short lines on every end card |
| No overall progress | "Section 2 of 4" with a bar, and minutes left in the tour |
| On a phone the navigation is in a closed drawer, so nothing is ringed | Ring the menu button (`nav-menu`) when a `nav-*` target is not drawn |
| If the control is missing, the card is silent | After 3 seconds: "I can't see that button here", with Take me there |
| `aim` finishes on **any** ticket edit; `trackMap` on any track edit | `ApiChange` gains `fields`: names of the body's top-level keys, never values. `aim` then needs `targetReleaseIds` |
| Dry run and import finish when the server **accepts** the job, before the report exists | Wait for markers shown when the run is finished |
| Attaching needs a file at hand | The card offers a small practice text file |
| Import needs a CSV and JSON | The card uploads a practice file and fills in the mapping |
| Saved step numbers count the person's filtered steps, so a change of rights shifts them | Save the index in the section's full list; resume at the next step that applies |
| "Skip section" sits beside Next | Move it into a small More menu with Pause |

### 3.1 Sample text

New hook `useTutorialSample(marker, fill)` in `apps/web/src/tutorial/samples.tsx`. A form registers how to fill itself; the card calls it. It fills but never submits, and does nothing outside a lesson.

| Form | Sample |
|---|---|
| New ticket | "Order coffee for the office" |
| Comment | "I called the supplier. They deliver on Friday." |
| Attach | `practice-notes.txt`, made in the browser |
| Checklist and items | "Before Friday": "Ask who drinks decaf", "Compare two prices" |
| Subticket | "Ask for a price list" |
| Time | "30m" |
| New track | Name "Garden project", key `TRY` plus two random digits, template **Scrum** |
| Search query | `track = LEARN AND dueDate <= endOfWeek()` (check the spelling with the parser) |
| Saved search, dashboard, plan, release | "My practice tickets", "My week", "Autumn plan", "1.0" |
| Outcome | "A happier office" |
| Workflow, status | "Practice workflow", "Waiting for a reply" |
| Person, group | "Sam Practice", `sam.practice+<random>@example.com`; "Practice group" |
| Template, field, visibility | "Weekly order"; "Budget" (number); "Practice privacy" with level "Only me" |
| Token, webhook | "Practice token", shortest expiry; `https://example.com/practice` with **On** unticked |
| Import | Three rows with an **id column of random ids**, plus the mapping JSON for the practice track |

The random row ids matter. The wizard sends no `system`, so every CSV import shares the name `csv`, and a row the importer has seen counts as "unchanged" even after its ticket was purged (`import/run.ts`). Without them, doing the lesson twice would import nothing.

---

## 4. Build plan

The tickets are T-400 to T-411 in `tickets.md`.

**T-400 must come first.** T-401 and T-402 can then run side by side. T-403 to T-409 need T-401. T-410 is last. T-411 is independent.

### T-400 Server: practice track, record, list (large)
- **Files:**
  - `packages/db/src/migrations/0114_tutorial_practice.ts`, `index.ts`, `schema.ts`, schema golden file
  - new `apps/server/src/tutorial/{made,practice,items}.ts`; `routes/tutorial.ts`
  - `request-scope.ts`, `events/bus.ts`, `origins.ts`
  - move track creation out of `routes/tracks.ts` into `tracks/create.ts` so both routes share it; list filter and `practice` in the track view
  - `routes/session.ts`, `authz/person-roles.ts`, `routes/authz.ts`, `notifications/subscriber.ts`
  - `privacy/erase.ts`, `privacy/export.ts`, `tokens/scopes.ts`, `events/catalogue.ts`, `audit/subscriber.ts`
- **Section list** in `routes/tutorial.ts`: add all new ids at once.
- **Seeding:** make tickets through `callRoute` (`tickets/caller.ts`) as the person, then the sprint with `createSprint` and `startSprint` (`sprints/lifecycle.ts`). Assign one ticket with `actorId: null`, which `occurrenceOf` turns into a "ticket assigned" notice.
- **Tests** `[AGL-026]`:
  - a member without the right gets a practice track; a second call returns the same one; nobody else sees it even when the default policy is open to all
  - role-giving refused; `managesTracks` stays false; no email
  - deletion purges and frees the key
  - items recorded only with the header, never with a token, never inside the practice track; a rolled-back change records nothing
  - each note and block; contract scenarios for every new route
- **Risks:** `emit()` runs in every change, so a failing insert would undo the person's change. Keep it to one insert with `ON CONFLICT DO NOTHING`.

### T-401 Web: the engine (large)
- **Files:** `api/changes.ts` (`fields`, `setChangeMarker`), `api/client.ts` (send the header), `tutorial/{TutorialProvider,CoachCard,steps,sections,client,fixtures}`, new `tutorial/samples.tsx`, `styles/surfaces.css`, `shell/AppShell.tsx` (`nav-menu`).
- **Step type additions:**
```ts
also?: { method: RegExp; path: RegExp }[];   // recorded, but does not finish the step
action?: 'practice' | 'sample' | 'trashTicket';
needs?: 'practice';                          // on the section
done: … | { request: { method; path; field?: string } }
```
- **Memory additions:** `practice {id,key,name}`, `plan`, `managed`.
- **Shared step** put after `intro` in every section with `needs: 'practice'`:
```ts
{ id: 'practice', action: 'practice',
  done: [request(POST, /^\/account\/tutorial\/practice-track$/)] }
```
- Fix the step list when a section starts, so making the practice track does not shift the numbers.
- **Audience levels:** add `runs` (access is not `none`), `maker` (may make tracks), and an `ai` flag.
- **Strings:**

| Id | English |
|---|---|
| `tutorial.step.practice.title` | Get your practice track |
| `tutorial.step.practice.body` | A track is a place for one piece of work. This one is private and full of examples, so nothing you do here touches real work. |
| `tutorial.coach.makePractice` | Make my practice track |
| `tutorial.coach.fill` | Fill it in for me |
| `tutorial.coach.waiting` | Your turn. I’ll move on when it’s done. |
| `tutorial.coach.missing` | I can’t see that button here. |
| `tutorial.coach.done` | Done |
| `tutorial.coach.learned` | What you learned |
| `tutorial.coach.nextSection` | Next: {title} ({minutes} min) |
| `tutorial.coach.tour` | Section {n} of {count} |

- **Tests:** provider, card stories (waiting, missing, end card, phone) in both skins; `changes.test.ts` proves only key names are passed.

### T-402 Web: Delete what I made (medium)
- **Files:** new `tutorial/{CleanUp,cleanUp}.tsx/.ts` (kind to order, call, wording), `client.ts`, end card, `TutorialsPage.tsx`, `FirstRunOffer.tsx`. Reuse `shell/ModalDialog.tsx`.
- Send no tutorial header during clean-up. Afterwards call the session's `refresh()`, and leave a page whose thing is gone.
- **Strings:** title, intro, four outcomes, about ten notes, one per refusal in 2.5, results. Examples: "Goes to the trash for {days} days", "Other people wrote {count} comments here", "This may be a real person", "Someone who runs {key} can delete it".
- **Tests:** order of calls; one failure does not stop the rest; 404 counts as done; interrupted run resumes; stories for mixed, all blocked, working and result.

### T-403 Repair the existing sections (large)
- `tracks`: drop `newTrack` and `trackForm` (they move to T-408); open the practice track instead.
- `boards`, now 3 minutes: `openBoard`, `moveCard` (unchanged `POST /boards/\d+/moves`, boards.ts:1412), look at filters (`board-filters`).
- New `sprints`:
```ts
{ id:'openBacklog', target:'track-tab-backlog', done:[route(/\/backlog(?:[/?]|$)/)] },
{ id:'complete', target:'sprint-complete', done:[request(POST, /^\/sprints\/\d+\/complete$/)] },
{ id:'report', target:'track-tab-statistics', page: practice('/statistics/sprint-report'),
  done:[route(/\/statistics\/sprint-report/)] },
{ id:'newSprint', target:'sprint-create', done:[request(POST, /^\/boards\/\d+\/sprints$/)] },
{ id:'planSprint', target:'backlog', done:[request(POST, /^\/sprints\/\d+\/tickets$/)] },
{ id:'startSprint', target:'sprint-start', done:[request(POST, /^\/sprints\/\d+\/start$/)] },
```
  Completing the running sprint first avoids 409 `sprint_active`.
- `search`: first step `palette`, target `palette-open`, done `appears('palette')`.
- `releases`: `aim` uses `field: 'targetReleaseIds'`, or `POST /boards/\d+/backlog/release` (backlog-planning.ts:273).
- `dashboards`: add `statistics`, target `track-tab-statistics`, done by route.
- `workflows`: `structure` gets `also: POST /statuses` (workflows.ts:426). `trackMap` moves to the practice track's **own** map page `#/manage/tracks/<id>/workflow-map`, target `own-workflow-map`, done `PATCH /workflow-maps/\d+` (workflow-maps.ts:489). No real track changes.
- `admin`: the role goes to the practice group in the practice track.
- `import`: `dryRun` done `appears('import-checked')`, `run` done `appears('import-finished')`.
- **New markers:** `sprint-complete` (`sprints/BacklogPage.tsx`, the `.sprint-complete` div), `board-filters` (`BoardPage.tsx`), `palette-open` and `palette` (`CommandPalette.tsx`), `own-workflow-map` (`OwnMap` in `WorkflowMapsPage.tsx`), `import-checked` and `import-finished` (`ImportWizard.tsx`).
- Rewrite every "stays on this site" and "open the ticket to delete it" text.

### T-404 Learning path and whole tour (medium)
- `sections.ts` (`path` group, order, new minutes), `TutorialPicker.tsx` (group headings), `FirstRunOffer.tsx`, `TutorialsPage.tsx` (three choices, Continue the tour).
- Show a section only once its steps exist, so each later ticket can merge alone.

### T-405 Basics: `ticket`, `inbox`, `account` (medium)

| Step | Target (marker, file) | Done | Title. Body |
|---|---|---|---|
| ticket.details | `ticket-details`, `TicketPage.tsx` | `PATCH /tickets/[^/]+` | Say who and when. Pick a person and a due date. |
| ticket.status | `ticket-status`, around `StatusMenu` | `POST …/transitions` | Move it along. The status says where the work stands. |
| ticket.checklist | `ticket-checklists`, `ChecklistsPanel.tsx` | `POST …/checklists/\d+/items` | Break it into small steps. |
| ticket.subticket | `ticket-subtickets`, `SubticketsPanel.tsx` | `POST /tickets` | Add a smaller ticket. For a part someone else can do. |
| ticket.link | `ticket-links`, `LinksPanel.tsx` | `POST …/links` | Connect two tickets. |
| ticket.time | `ticket-activity`, `ActivityPanel.tsx` | `POST …/time-entries` | Note the time you spent. |
| ticket.history | `ticket-activity` | `appears('ticket-history')` | See everything that changed. |
| inbox.open | `nav-inbox` | route `#/inbox` | Open your inbox. News about your tickets lands here. |
| inbox.read | `inbox-list`, `InboxPage.tsx` | `PATCH /inbox/\d+` (inbox.ts:409) | Mark it as read, or put it off until tomorrow. |
| inbox.follow | `ticket-follow`, `TicketPage.tsx` | `(PUT\|DELETE) …/followers/[^/]+` | Choose what you follow. You already follow tickets you made. |
| inbox.settings | `notification-settings`, `NotificationsSection.tsx` | `PATCH /account/notification-preferences` | Choose what reaches you. |
| account.look | `account-appearance`, `AppearanceSection.tsx` | `PATCH /account` | Light or dark? |
| account.security | `account-two-factor`, `TwoFactorSection.tsx` | Next | A second lock on your account. You can set it up now or later. |
| account.sessions | `account-sessions`, `SessionsSection.tsx` | Next | See where you are signed in. |

If time tracking is off for the site, `ticket.time` must be skipped. Account and notification choices are the person's own and are not put back; the end card says so.

### T-406 Everyday: `views`, `ai` (medium)

| Step | Target | Done | Title |
|---|---|---|---|
| views.list | `track-tab-list` | route `/list` | See your tickets as a list |
| views.add | `list-add`, `AddTicket` in `ListPage.tsx` | `POST /tickets` | Add one from the list |
| views.calendar | `track-tab-calendar` | route | See them by date |
| views.moveDay | `calendar`, `CalendarView.tsx` | `PATCH /tickets/[^/]+` | Drag a ticket to another day |
| views.timeline | `track-tab-timeline` | route | See how the work overlaps |
| views.stretch | `timeline`, `TimelineView.tsx` | `PATCH /tickets/[^/]+` | Make a bar longer |
| ai.ask | `ai-ask`, `AskQuery.tsx` | `POST /ai/query` | Ask in your own words |
| ai.draft | `ai-draft`, `DraftFromText.tsx` | `POST /ai/drafts` | Turn a note into tickets |
| ai.summary | `ai-summary`, `SummaryPanel.tsx` | `POST …/ai/summary` | Get the short version |

Offer each AI step only when its feature is available for the practice track (`query-from-text`, `assisted-creation`, `summarize`). The intro says these calls use the site's AI budget. A strict site leaves the practice track without AI; then hide the section.

### T-407 Planning: `outcomes`, `plans` (medium)

| Step | Target | Done | Title |
|---|---|---|---|
| outcomes.open | `track-tab-outcomes` | route | Open Outcomes. A goal that several tickets serve |
| outcomes.make | `outcome-new`, `TrackOutcomesPage.tsx` | `POST /tickets` | Write down a goal |
| outcomes.attach | `backlog` | `POST /boards/\d+/backlog/parent` (backlog-planning.ts:257) | Put tickets under it |
| plans.open | `nav-plans` | route `#/plans` | Open Plans |
| plans.start | `plan-new`, `PlansPage.tsx` | `appears('plan-form')` | Start a plan |
| plans.form | `plan-form` | `POST /plans` (plans.ts:484) | Name it and pick your practice track |
| plans.timeline | `plan-tab-timeline`, `PlanPage.tsx` tabs | route | See the whole plan in time |
| plans.whatIf | `plan-scenario-new`, `PlanScenariosPage.tsx` | `POST /plans/\d+/scenarios` (plan-scenarios.ts:506) | Try a what-if. Real tickets do not change |

`steps.test.ts` must learn the `plan-tab-${id}` pattern, as it knows `track-tab-`.

### T-408 Managing a track: `newTrack`, `templates`, `fields`, `permissions` (large)

| Step | Target | Done | Title |
|---|---|---|---|
| newTrack.start, .form | `new-track`, `new-track-form` | `appears`, `POST /tracks` | Make a track. Choose Scrum |
| newTrack.run | `nav-administration` | route `#/manage/tracks/\d+` | Open the page for running it |
| newTrack.people | `track-give-role`, `TrackPeoplePage.tsx` | Next | Who may do what. Giving a role gives real access |
| newTrack.area | `area-new`, `AreasPage.tsx` | `POST /tracks/\d+/areas` (releases.ts:1018) | Name a part of the work |
| templates.open, .form | `template-new`, `template-form` | `appears`, `POST /ticket-templates` | Save a ticket you write often |
| templates.use | `create-ticket` | `POST /ticket-templates/\d+/tickets` or `POST /tickets` | Use it |
| fields.new, .form | `field-new`, `field-form`, `FieldsAdminPage.tsx` at `#/manage/tracks/<id>/fields` | `appears`, `POST /fields` (fields.ts:881) | Add your own field |
| fields.fill | `ticket-details` | `PATCH /tickets/[^/]+` | Fill it in |
| permissions.policy | `visibility-new`, `VisibilityPage.tsx` at `#/manage/tracks/<id>/visibility-policies` | `POST /visibility-policies` (visibility.ts:402) | Decide who sees a ticket |
| permissions.level | `visibility-level` | `POST /visibility-policies/\d+/levels` (visibility.ts:556) | Add a level |
| permissions.why | `explain-form`, `PermissionExplainerPage.tsx` | `appears('explain-answer')` | Ask why someone can or cannot |

`nav-administration` is not in `NAV_ITEMS`, so `steps.test.ts` must add it.

### T-409 Running the site: `connections`, `care`, file deletion (medium)

| Step | Target | Done | Title |
|---|---|---|---|
| connections.token | `token-form`, `TokenForm.tsx` | `POST /account/tokens` (tokens.ts:127) | Make a key for a program. Shown once; never share it |
| connections.webhook | `webhook-new`, `WebhooksPage.tsx` | `POST /webhooks` (webhooks.ts:157) | Tell another program. **Untick On first**, so nothing is sent |
| connections.mcp | `mcp-settings`, `McpPage.tsx` | Next | Let an AI assistant read your tickets |
| care.trash | Card button `trashTicket`, calling `DELETE /tickets/:id` on a practice ticket | That request | Put a ticket in the trash |
| care.restore | `trash-list`, `TrashPage.tsx` | `POST /tickets/[^/]+/restore` | Bring it back |
| care.backups | `system-backups`, `SystemPage.tsx` | Next | Check the last backup |
| care.audit | `audit-list`, `audit/AuditPage.tsx` | Next | See who changed what |

Includes `DELETE /admin/imports/files/:name` with its event, contract scenario and tests.

### T-410 Manual, records, whole-tour test (medium)
- **ADR:** new `docs/adr/0123-practice-track-and-tutorial-clean-up.md`; amend ADR-115 (what is made is now deleted on request; sections; safe workflow step).
- **Spec:** update AGL-025; add AGL-026 (practice track and clean-up) to `docs/specs/01b-core-work-tracking.md` and `requirements-index.csv`.
- **Manual:** `use/tutorials.md` (rewrite), `admin/tracks.md` (practice tracks), `admin/import-export.md`, `use/account.md`.
- **e2e** `tutorial.spec.ts`, desktop and phone:
  - a member takes the basics, deletes everything, and the practice track is gone
  - close half way, sign in elsewhere, clean up from Settings
  - an administrator does workflows then admin, and clean-up leaves no workflow, status or group
  - update the existing counts (5 offered, 3 ticked)

### T-411 Separate: delete controls (small, recommended)
Add delete to the ticket, release, sprint and saved search pages with `DangerAction`. The routes exist. Useful beyond the tutorial.

---

## 5. Decisions for the owner

1. **May every signed-in person have a practice track, even if they cannot make tracks?** I recommend yes: without it, members cannot finish or clean up the basic lesson.
2. **Delete the practice track for good, with no undo?** I recommend yes: it holds only practice content, and the trash would block repeating a lesson.
3. **Leave the four risky kinds unticked** (2.6) instead of ticking everything? I recommend yes.
4. **Remove forgotten practice tracks after, say, 60 idle days?** Not included; reminders only.

## 6. Not confirmed

- Whether wave 32 will use migration 0114.
- That purging a local-mode track owning its own workflow, map and fields has no foreign-key problem. The comments in `purge.ts` say the rest cascades; test it in T-400.
- How the ticket history shows the system-assigned ticket. The inbox would say "Someone assigned it to you".
- Purge time inside one request; I expect it to be short for a few dozen tickets.
- That repeated CSV rows come back "unchanged": read from the code, not run.
- Exact spelling of the sample query.
- Exact lines for markers in `BoardPage`, `McpPage`, `AuditPage`, `AreasPage` and the plan tabs: files confirmed, places not.

### Critical Files for Implementation
- apps/server/src/routes/tutorial.ts
- apps/server/src/events/bus.ts
- apps/server/src/routes/tracks.ts
- apps/web/src/tutorial/TutorialProvider.tsx
- apps/web/src/tutorial/steps.ts
