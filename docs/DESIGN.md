# Reproducing Claude / Cursor Projects in DSH with a plugin

Research findings, feasibility assessment and a working prototype (v1). Every
conclusion below is based on the actual source and documentation of the
DeepSeek Harness installed on this machine (desktop profile,
`@deepseek-ai/dsh` 0.2.2-rc.3) and on the official Claude / Cursor
documentation as of 2026-11.

---

## 0. Conclusion

**It can be built, and no fork is needed.** Of the six core capabilities, 1, 2,
3, 4 and 6 can be reproduced completely by a single plugin; item 5 — "always-on
in the cloud + external event triggers" — can only be reproduced within one
machine, because a multi-tenant cloud sandbox is a Host capability, not
something a plugin can add.

The prototype is written, installed into the desktop profile, and verified end
to end on the Host side:

- Plugin directory: [projects-plugin](..)
- Host: project store + same-origin `/projects-api/*` routes + 9 `projects_*`
  tools + subagent dispatch and write-back
- Client: a **Projects** entry in the left sidebar + a full-page board in
  `main` (project list / coordinator conversation / settings dialog with the
  archive and permanent-delete actions / task board / approval)
- Zero Host changes: only public extension points were used (slot, tool,
  webServer, subagents, locale)

---

## 1. Capability comparison

| # | Projects capability | How Claude / Cursor does it | The DSH mechanism it maps to | Plugin-feasible | Prototype status |
|---|---|---|---|---|---|
| 1 | Coordinator: the single conversation entry point, which only splits, dispatches and accepts | coordinator agent / coordinator conversation | a real Session embedded in the project page (`main` declares a session sub-slot + a `conversation.content` factory) + the `projects_*` tools | ✅ | ✅ Done (the coordinator conversation sits in the right column of the project page; no navigation away) |
| 2 | Parallel workers: own context, own environment, delivers PRs/docs | cloud thread (own branch + repo copy) / isolated VM + branch | `ctx.subagents.startActivation({provider:'spawn', parent, delivery:'parent'})`: each worker is its own Session with its own context; `cwd` sets the working directory | ✅ (branch isolation via an opt-in worktree) | ✅ Done (parallel + concurrency cap + result write-back + opt-in per-task worktree/branch isolation) |
| 3 | Long-lived shared memory: every worker reads and writes it, and humans can view and edit it | `MEMORY.md` index / Agent Store synced files | a per-project `memory.md`: dispatch injects a **section index** (titles + character counts, not the full text); workers read and append one section at a time with `projects_memory`; the page edits it directly; over-budget content is archived automatically | ✅ | ✅ Done |
| 4 | Task status and visibility: overview panel + outputs | Overview (Threads/Library) / List+Board | a three-column page: column 3 is the Threads panel, which groups task cards by status; click a card to open its detail page (the worker session, whose output is its final message); a 4s poll | ✅ | ✅ Done (grouping, output, worker session, search, group show/hide and folding; the detail header also shows read-only start/finish time, elapsed duration, the failure reason for a failed task, and its dependency list) |
| 5 | Continuous running and autonomous progress: cloud, watching PRs/CI, scheduled or event triggers | an always-on Cloud VM / Slack, schedule, PR subscriptions | an always-on local process; `ctx.schedule` (cron) plus goal/ralph loops can do "scheduled + autonomous rounds"; no cloud, no built-in Slack/PR subscription | ⚠️ Partial | ❌ Not in v1 (see §5, next steps) |
| 6 | Human gatekeeping: autonomy, concurrency, approval points, pause/archive | auto mode + permission prompts / Input Needed + an approval switch | per-project `autonomy` (manual/auto) + `concurrency` (1-8) + per-task `approved` + `archived` + `paused`; approval happens on the page | ✅ | ✅ Done (in manual mode, dispatching an unapproved task is refused by the tool; `paused` refuses new dispatches without interrupting running workers) |
| 7 | Project configuration: instructions, codebase, environment, tools, model | Project settings | instructions (≤16000 characters), workspace (the native directory picker, may be empty), concurrency, autonomy, memory budget/auto-compaction; models and tools can be extended with an agent preset | ⚠️ Partial | ✅ instructions / directory picker / concurrency / autonomy + a per-project model and reasoning effort (project default + task override + `agentPreset`) + `autoCompact`/`memoryBudget`; ❌ per-project tool restrictions |
| 8 | Library / output store | Library (files, artifacts) | project workspace files + task output; no separate library UI | ⚠️ Partial | ❌ Not in v1 |
| 9 | Usage control | plan limits / spend limit | the Host already has a token meter and session statistics; the plugin does not rebuild them | ✅ (reuses the Host) | — |
| 10 | Cloud and local execution | cloud by default, a local agent can be pulled in | local only; `cwd` can point at any directory | ❌ cloud | — |
| 11 | Team collaboration / multiple people | multiplayer: a shared board + Context | no built-in multiplayer; the LiveShare plugin can share a single session, which is not a shared project | ❌ | — |

---

## 2. Prototype architecture

```
human ── project page (main slot: projects, three columns)
   ├── column 1: project list (the `+` glyph in the header opens the create dialog;
   │              the fold glyph collapses the column to 44px)
   ├── column 2: main conversation (the coordinator, a real embedded Session);
   │              the gear glyph in the header opens the settings dialog
   │              (two groups: General, with archive and delete last, and
   │              Shared memory)
   └── column 3: Threads panel (grouped by status; search/filter glyphs in the
                  header; click a card to open the detail page = the worker session)
                  │
                  │  "Start coordinator" = create/reuse the Session + send the board snapshot
                  │  (the rules are a system prompt section the Host renders per step)
                  ▼
        coordinator agent (an ordinary Session, right there in column 2)
                  │ projects_add_task / projects_dispatch
                  ▼
        Host plugin (project store + /projects-api + projects_* tools)
                  │ ctx.subagents.startActivation
                  ▼
        worker subagent (own Session / own context)
          · prompt = project instructions + memory section index + task brief
          · cwd = project workspace
          · appends its conclusions with projects_memory when it finishes
                  │ subagent/end
                  ▼
        Host plugin writes the last assistant message back onto the task → status review
                  │
        human accepts (resolve / retry / add a follow-up task)
```

### Data

```
$DSH_HOME/projects/<projectId>/project.json             # project + tasks
$DSH_HOME/projects/<projectId>/memory/<name>.md        # live topic files (frontmatter + body)
$DSH_HOME/projects/<projectId>/memory/MEMORY.md        # generated, read-only live index
$DSH_HOME/projects/<projectId>/memory/archive/         # whole topic files moved out by auto-compaction
$DSH_HOME/projects/<projectId>/memory.bak.md           # untouched legacy single-file memory after migration
```

**Memory archiving**: after an `append` / `write` (both the tool surface and the
page's `POST .../memory` count), once the total live memory exceeds
`memoryBudget` characters and `autoCompact !== false`, the Host keeps the newest
whole topic files that fit 60% of the budget and moves the older files into
`memory/archive/`. Files are never split and the newest file always stays. The
project write lock is held across plan → move → regenerate `MEMORY.md` → verify
that none of the moved files is still live → record `lastCompaction`; the single-
flight guard prevents two compactions of the same project from interleaving. If
a step fails, already-moved files are moved back and the index is rebuilt;
nothing is silently dropped. Archived files stay readable with
`projects_memory {action:'read', name:'<name>'}` and `action:'index'` lists them
after the live index (bounded summary); **the worker prompt's index deliberately
excludes the archive**. `project.lastCompaction = {at, before, after, archived}`
records the most recent compaction.

**Memory restore**: the page receives archived file metadata in `archivedFiles`
(each entry carries its `fileName`, description, size, date and `archived: true`),
so it can list them beside the live files. `POST .../memory/:name/restore` — or
`projects_memory {action:'restore', name, fileName}` — moves one archived file
back into the live memory under its canonical logical name `<name>.md` and
rebuilds `MEMORY.md`. An archived `fileName` disambiguates files whose logical
name is the same; a live file already using that name (or an ambiguous name
when no `fileName` is given) is refused with 409. Restore itself never starts
auto-compaction. It returns `autoCompact`, live `count`/`total`, `budget` and
`overBudget`; if the live total exceeds the budget, the next memory write or
append can compact again and re-archive the older restored file when
`autoCompact` is on. With `autoCompact: false` it stays live over budget.

Legacy data: on first touch a single `memory.md` is split at `## ` headings into
individual topic files, a legacy `memory-archive.md` is moved into `memory/archive/`,
and the original `memory.md` is renamed to `memory.bak.md` (kept for manual
recovery, not rewritten by later compactions). Frontmatter and bodies are read
with LF or CRLF line endings and rewritten with LF.

**Writes**: every project mutation (`updateProject`, task add/update/resolve/
approve/remove, dispatch, continuation, settlement, compaction) runs under a
per-project promise queue; memory writes additionally take a per-file queue first
(file lock → project lock order). This covers all writers in one Host process, not
two processes sharing `DSH_HOME`. `writeFileAtomic` writes and fsyncs a 0600
temporary sibling, then renames it over the target, retrying `EPERM`/`EBUSY`/
`EACCES` three times with backoff. A failed rename removes the temp file and
leaves the old target; on POSIX the parent directory is fsynced best-effort after
a successful rename. `EXDEV` alone falls back to an in-place 0600 write and loses
the fsync guarantee. Tasks beyond 200 in an existing project file raise
`project_too_many_tasks` instead of being truncated; `append_brief` rejects an
addition or combined brief over 8000 characters with `brief_too_long`.

Project: `id / name / goal(instructions) / workspace / autonomy / concurrency /
model / reasoningEffort / agentPreset / autoCompact / memoryBudget /
worktreeIsolation / lastCompaction / archived / paused / tasks[]`
(`workspace` is optional: the page opens the Host's own native directory picker
through `ctx.uiWorkspace.pickDirectory()`, and a project without a directory
inherits the coordinator session's directory)
Task: `id / title / brief / status(queued|running|review|failed|blocked|resolved) /
approved / dependsOn / model / reasoningEffort / agentPreset / childSessionId /
childName / branch / worktreePath / worktreeDegraded / worktreeNote / output /
stopReason / createdAt / updatedAt / startedAt / finishedAt`
(`model` / `reasoningEffort` / `agentPreset` are defaults at project level and
are overridden by the same-named task field; an empty value means inherit, and
the final fallback is the Host default)

### Host ([host/index.js](../host/index.js))

- `export const inject = ['webServer', 'tools']`; `subagents` is read optionally
  with `ctx.get()`, so the board still works when no subagent service is
  present.
- `ctx.webServer.register({ kind: 'prefix', path: '/projects-api', handler })`:
  same-origin REST, the same approach as the installed `@mailly/dsh`.
- `ctx.tools.register(...)` registers 9 tools: `projects_list / projects_create /
  projects_update / projects_get / projects_add_task / projects_update_task /
  projects_memory / projects_dispatch / projects_delete`. `projects_get` returns
  the task list and the **memory index** (titles + character counts), never the
  memory body.
- `ctx.on('subagent/end', ...)` is registered unconditionally at apply time, so
  a `subagents` service mounted later is still observed. The listener finds the
  task by `childSessionId` under the project write lock and writes `output`,
  `status` and `finishedAt` back onto it; an already-settled task is left alone.
- `subagents` is read with `ctx.get()` when a tool actually needs it. Dispatch
  uses the plugin's own `AbortController` (not `exec.signal`). For a continuation,
  the signal owns only the hand-off: after the inbox accepts the message, abort
  does not stop the resumed turn. Unloading aborts pending starts/hand-offs and
  removes the settlement listener; a worker turn already accepted may keep running
  in-process, and its settlement is no longer recorded after unload.
- Dispatch and settlement take the project lock around the gate → start → write
  sequence, so two concurrent dispatches cannot both pass the concurrency gate
  and a settlement cannot overwrite a concurrent board edit. A continuation writes
  `running` (clearing `finishedAt`, `stopReason`, `output` and the delivered
  `pendingNotes`) before calling `sendMessage`. If delivery is refused, the previous
  task fields are restored and written back (a failed fresh start then sees the
  restored state); if the pre-delivery write itself fails, `dispatchTask` throws and
  neither delivers nor starts a fresh worker. A failed rollback is fatal too.
  A project-level `paused` Boolean is set through `PATCH /projects-api/projects/:id`
  or the `projects_update` tool. The dispatch gate returns a refusal before starting or
  continuing any task while it is true; running workers, their worktrees and
  their branches are left untouched, and toggling it off admits new dispatches
  again. Pausing neither archives the project nor runs archive/worktree cleanup.
- Task dependencies are declared only when a task is added
  (`projects_add_task.depends_on` / `addTask({dependsOn})`, at most 20 ids); no
  Host tool exposes changing the list later. The dispatch gate requires every
  dependency to be `resolved` (`review` is not enough): unresolved blockers are
  returned by id and status; an unknown id, a self-reference or a dependency
  cycle is an error, so no worker starts. The page shows the list read-only.
- Run facts are stored when workers start and settle: `startedAt`, `finishedAt`
  and, for a failed task, `stopReason`. The detail header renders them with a
  computed elapsed duration (including elapsed time so far while running); it
  shows missing timestamps as not started/not finished and a missing
  `stopReason` as not recorded. Legacy tasks are not back-filled with invented
  times. This adds no task-writing route or control to the page.
- HTTP `/sessions/restore` accepts only a session id recorded as some project's
  `coordinatorSessionId` or a task's `childSessionId`; any other id returns 404
  `session_not_found` before the workspace registry is called. Unexpected route
  exceptions are logged with a random `requestId` and returned as 500
  `{error:'internal_error', requestId}`; only errors carrying an explicit HTTP
  status keep their message for the browser.

- Permanent project deletion is `DELETE /projects-api/projects/:id` with a JSON
  `confirmName` that must equal the stored name after trimming, and the
  `projects_delete` tool with `project_id` + `confirm_name`. The Host takes the
  project write lock and refuses (before touching files) a missing or mismatched
  name (400), a memory compaction in flight, or a task that is live or still has
  a controller (409 `project_has_active_workers` with `activeTasks` in
  `details`). Eligible worker sessions are archived through
  `workspaceRegistry.archiveSession` once per session id; missing registry
  (503), an active session (409) or another archive error (500) aborts with
  `details.stage: 'archive_sessions'` and leaves the project intact. The
  coordinator session, the caller's own session (`exec.agent.id`) and any
  session id recorded by another project are never archived and are reported as
  `skipped` with a reason; unknown sessions count as `alreadyGone`. Managed
  worktrees and their `task/<id>` branches are removed next; any failure aborts
  with `details.stage: 'worktrees'` (500) after recording the cleanups that did
  succeed, so a retry can finish. Only then is the project directory renamed
  to a `.deleting-<id>-<random>` tombstone under `$DSH_HOME/projects`, the
  controllers, list cache, coordinator index and child-session index are
  dropped, and the tombstone is erased recursively. A rename failure keeps the
  project (`details.stage: 'remove_files'`); an erase failure still returns
  `deleted: true` with `cleanup.complete: false` and a warning. The workspace
  and session logs on disk are never touched. The page appends that warning to
  its localized deletion notice (never showing the plain clean-deletion text),
  and `projects_delete` prints a `Cleanup warning:` line; the leftover tombstone
  is outside the board and still needs manual removal.

### Plugin identity and display title

The npm package and the Client module registration id stay
`@jktantan/dsh-plugin-projects`, and the Host row's `name` in
`cordis.patch.yml` matches it. DSH reads the Plugins list and detail-header
title from `meta.title` in the exported locale JSON files rather than from
the package name. The display title is **Projects** in `locale/en.json` and
**项目** in `locale/zh.json`; the scoped package and component identifiers
remain visible in the plugin detail metadata because they are the resolution
identity. The row id `projects`, Client registration id,
slot names, locale namespace and `$DSH_HOME/projects` data directory are
internal identities and stay unchanged.

### Client ([client/index.js](../client/index.js))

- `window.__ModuleLoader__.load({ id: '@jktantan/dsh-plugin-projects', factory })`;
  `factory` returns `{ inject: ['slots','locale','uiWorkspace','sessions'], apply }`.
- `ctx.slots.inject('sidebar.panellist', ...)`: the **Projects** entry in the
  left sidebar plus a hand-drawn icon (a 24 grid, stroked, `currentColor`, a
  stacked-card shape).
- `ctx.slots.inject('main', ...)`: the full-page board with `key: 'projects'`
  (the same mechanism as the Plugins and Schedules pages).
- `ctx.slots.inject('projects.conversation', ...)`: the coordinator conversation
  embedded in the project page (a `conversation.content` factory).
- `ctx.slots.inject('tool.call.toolview', ...)`: `key: 'projects_dispatch'`,
  which renders every dispatch in the conversation as a clickable task card
  (clicking it opens that task's detail view).
- Styling uses only `--dsw-*` theme tokens (`--dsw-alias-*` mostly, plus
  `--dsw-radius-*` / `--dsw-focus-ring-*` / `--dsw-elevation-*`); bilingual, and
  it follows the Host theme.
- Board reads are owned by the latest request: list and detail loads carry a
  monotonic token, a detail response is applied only when its token and the still
  selected project both match, and selecting another project clears the old board
  until the new detail arrives. The 4s poll is one-flight and schedules its next
  timer only after the previous round finishes; it pauses in a hidden tab and
  loads once when the tab becomes visible again.
- Closing settings, the memory editor or switching groups checks for unsaved
  instructions or a dirty memory buffer and asks before discarding; Escape, the
  mask and the dedicated close controls share those guards. While a save, delete
  or task write is `busy`, closing is refused. A memory preview/editor remembers
  its project and request token, so a late body is ignored after closing,
  switching projects or reopening the same file name.
- The General settings **Threads** section owns the **Pause dispatch** switch.
  Turning it on writes `paused: true` through the existing project-settings PATCH;
  the project header and list meta show a localized Paused badge. The switch
  does not archive the project, touch running workers or clean up worktrees.
  The page also shows a paused project's state after polling.
- Task detail headers show read-only run facts: Started, Finished, Duration (a
  running task's elapsed time is computed from `startedAt`), Failure reason only
  when the status is `failed` (the raw `stopReason`, or a not-recorded label),
  and Dependencies with each task's title and status, or a missing-task marker.
  Tasks without stored stamps show not-started/not-finished labels. These facts
  contain no buttons, inputs or task-writing calls.
- The Shared memory list shows archived files in their own section using
  `archivedFiles` metadata and keys rows by the archived `fileName` so duplicate
  logical names stay distinct. Opening an archived file shows its body read-only
  with a **Restore file** action that POSTs to `.../memory/:name/restore` using
  the archived `fileName` when present. Edit and delete remain disabled for it.
  After a restore the preview closes, the board refreshes and the row reuses its
  fileName as the key; when the response says `overBudget`, the notice adds the
  auto-compaction on/off boundary described under Data.
- The coordinator Session is retained with the `conversation` facet; the embedded
  boundary is keyed by `sessionId` and clears an old failure when the Session
  changes. A failed coordinator start releases the reference it retained and
  restores the previously recorded `coordinatorSessionId`; a stale retained
  Session is released before a fresh one is retained. Before creating, the page
  requires both `sessions.create` and `sessions.retain`. If an attempt created
  a new Session and then failed before its prompt was confirmed delivered, the
  catch path runs cleanup in order: release that reference, roll back the
  binding, and only then — if the project is known not to reference the new id
  — call `uiWorkspace.archiveSession(id, { stopActivity: true })`. A failed
  binding rollback skips archiving because the project may still point at the
  Session; a missing or failing archive API never hides the original start
  error. Cleanup tracks only the id created by this call, so a stale saved id is
  never archived. This is best-effort hiding, not deletion: the Session remains
  on disk and only disappears from the default sidebar.
- The right-click delete confirmation owns one tracked timeout: closing the menu,
  re-arming, a too-early second press and page unmount clear the previous timer,
  so an old expiry cannot disarm a later confirmation for the same task.

---

## 3. The reusable conclusions that matter most for DSH

1. **A full page needs no Host change**: `main` is a keyed slot, and the sidebar
   entry's id is the dispatch key. `client-ui-plugin-manager` (the Plugins page)
   and `client-ui-schedule` (the Schedules page) both work this way, so a
   third-party plugin can copy the pattern.
2. **A plugin can ship its own backend**: `ctx.webServer.register({kind:'prefix'})`
   plus a same-origin `fetch` is the least-effort path for a user plugin to get
   data today (proven by `@mailly/dsh`). There is no need to touch the Remote API
   gateway.
3. **Coordinator/worker = an ordinary Session + a subagent**:
   `ctx.subagents.startActivation` with `delivery:'parent'` notifies the parent
   agent when a worker finishes — exactly "the worker hands the result back";
   `delivery:'caller'` instead suits a plugin that collects results itself.
4. **Shared memory as a file + a section index in the prompt** is the closest
   thing to Claude's `MEMORY.md` model, and humans can edit it directly; the
   index decouples prompt size from memory size, and over-budget content is
   archived whole sections at a time instead of being silently truncated.
5. **An approval point can be data**: `autonomy=manual` + `task.approved`,
   checked by the tool before dispatch and granted by the page. That is closer to
   the Projects product semantics than intercepting tool calls for permissions.
6. **The coordinator rules are a system prompt section, not a user message**:
   `ctx.systemPrompt.section({name:'projects:coordinator', order:700, text})`
   registered through `ctx.inject(['systemPrompt'])`. The provider reads the live
   Agent off the assembly context (`context.agent.session.id`) and returns text
   only for the Session a project recorded as its coordinator — every other
   Session gets `''`, which `renderPrompt` drops, so its prompt is byte-identical
   to a profile without this plugin. The rules are re-rendered from the running
   plugin on every step, so a plugin upgrade reaches an existing Session without
   appending anything (the fingerprint/update-message mechanism this replaced is
   gone). The goal and the task list stay in the first user message: they are
   board state, and a changing system prompt would rewrite the cached prefix on
   every step.

---

## 4. The real gaps against Claude / Cursor

| Gap | Why a plugin cannot close it | What works today instead |
|---|---|---|
| An isolated cloud VM that keeps running after you close the laptop | needs a managed execution environment; DSH is a local process | an always-on local process + `ctx.schedule`; it stops when the laptop sleeps |
| A git branch per task + an automatic PR / CI watch / auto-fix | needs a GitHub integration and PR lifecycle management | `dsh-experimental-tool-worktree` (one worktree per task) + the `gh` CLI; can be built into the plugin later |
| Shared memory across machines (Agent Store) | needs a sync service | put the project directory on iCloud/Dropbox or in a git repository |
| Multiplayer, a shared board | needs accounts, permissions and realtime sync | the LiveShare plugin can only share a single session |
| Usage/billing, a daily thread cap | Host/platform layer | the Host token meter + session statistics |
| Slack / PR event triggers | needs a webhook intake | a scheduled task + an external script calling the `projects_*` tools (needs a wrapper first) |

Conclusion: **80% of the product shape can be a plugin; the remaining 20% is the
two pieces of infrastructure — "cloud" and "multiplayer" — and neither can be
added by forking. They need a server.**

---

## 5. Next steps (ordered by value for effort)

1. **Per-task git worktree isolation**: create a worktree for the task before
   dispatch, point `cwd` at it, record the branch on the task; merge or discard
   it after acceptance.
   **Status: done**, as an opt-in project setting (`worktreeIsolation`, a
   boolean, off by default) rather than always-on. Dispatch creates
   `<workspace>/.worktrees/<taskId>` on branch `task/<taskId>` with
   `git worktree add` (built in the plugin, not by reusing
   `dsh-experimental-tool-worktree`) and points the worker's `cwd` there; the
   task records `branch` and `worktreePath`. The workspace must be a git
   repository that **already ignores `.worktrees/`**: dispatch refuses with an
   actionable error rather than leaving an untracked directory in `git status`,
   and a start that fails after creation removes the checkout it just made. A
   workspace that is not a git repository (or is missing) degrades instead of
   failing: the worker runs in the shared workspace and the task records
   `worktreeDegraded` (`not_a_git_repository` / `workspace_missing`) plus a
   readable `worktreeNote`. The worktree **survives acceptance** — the human
   reviews and merges it, nothing is merged automatically — and is removed with
   its branch when the task is deleted, on a best-effort basis when the project is
   archived (archiving collects per-task failures instead of refusing), and as a
   required cleanup step when the project is permanently deleted (a failed
   cleanup keeps the project on the board and can be retried).
2. **Scheduled / event-triggered runs**: use `ctx.schedule` to create a task that
   "checks queued tasks every N minutes and dispatches them", or hook the `goal`
   / ralph loop for autonomous rounds.
   **Status: not done.**
3. **Per-project model / tool restrictions**: store an agent preset id in the
   project config and pass `agentPreset` on dispatch.
   **Status: done (the model half).** Project-level `model` + `reasoningEffort`
   with same-named task overrides (`task.model || project.model`, the same for
   effort), translated into `startActivation`'s `agentOptions` at dispatch;
   `agentPreset` is passed through as-is; `GET /projects-api/models` exposes the
   available models (with each model's effort list) and presets (when the Host
   has no `llm` service it returns `enumerable:false` and the UI degrades to a
   free-text field). **Tool restrictions are still not done.**
4. **Global pause / reporting frequency**: a project-level `paused` field
   checked before dispatch; reporting frequency as a notification policy.
   **Status: partial.** Project-level dispatch pause is done (`paused`,
   project settings PATCH / `projects_update`, checked before any new dispatch
   or continuation, with a page switch and Paused badge). Running workers and
   worktrees are not touched. A pause spanning all projects and any notification
   or reporting-frequency policy remain not done.
5. **Output library**: collect task outputs and workspace files into a
   "material" area of the project page, with attachments.
   **Status: not done.**
6. **Teams**: wait for LiveShare / multiplayer infrastructure, or start with
   "put the project directory on a shared drive".

---

## 6. Verification status

| Item | Result |
|---|---|
| Installation | `plugin_manager install_bundle` → `application: applied`, no warning |
| Host routes | `GET /projects-api/projects` → `200 {"projects":[]}` |
| Host tools / storage / dispatch / write-back | the full automated suite passes (`npm test`: both test suites, 100+ tests): tool registration (9), project CRUD and settings updates, memory append/overwrite/index/read-by-section, over-budget auto-compaction and archiving, the manual approval gate, dispatch arguments and prompt assembly, `subagent/end` write-back, HTTP routes, page write-surface isolation, legacy data migration, the concurrency gate, model/effort routing, Threads grouping and cards, in-conversation dispatch cards, column widths / fold persistence, control and Host primitive alignment, dialogs (focus/Esc/scroll lock), and the optional session archive when deleting a task. This includes the project-level dispatch pause gate (PATCH and tool, a real worktree left intact while paused), the dependency gate, archived memory listing/restore with over-budget auto-compaction boundaries and duplicate-name refusal, and the read-only Client facts and restore flow |
| Status model | `done` is gone. `status` is a single enum — `queued\|running\|review\|failed\|blocked\|resolved` — and `resolved` is the human verdict; there is deliberately no second `resolved` boolean. Legacy data migrates on read: `status:'done'` or `resolved:true` → `status:'resolved'`; an unknown status → `queued` |
| HTTP write surface | the page writes only through narrow doors: `PATCH /projects-api/projects/:id` writes **project settings** (name/goal/workspace/autonomy/concurrency/model/reasoningEffort/agentPreset/autoCompact/memoryBudget/archived/paused) and never touches task status; `DELETE /projects-api/projects/:id` permanently deletes the project only with a JSON `{confirmName}` equal to its name, after eligible worker sessions have been archived and managed worktrees removed (see the project-deletion row); `PATCH .../tasks/:taskId` accepts only `status`, and only `resolved` (accept) or `review` (take the acceptance back); `POST .../tasks/:taskId/approve` writes only `approved:true` (idempotent); `POST .../memory/:name/restore` moves one archived memory file back to live (no compaction itself). `output`/`title`/`brief` are always 400 over HTTP; `POST /projects/:id/tasks` was removed (404), so tasks can only be derived by the coordinator with `projects_add_task` |
| HTTP route list | everything hangs under the `/projects-api` prefix, in these path groups: `GET\|POST /projects`, `GET\|PATCH\|DELETE /projects/:id` (PATCH = project settings, including `paused`; DELETE = permanent deletion with `confirmName`), `GET\|POST /projects/:id/memory`, `GET\|DELETE /projects/:id/memory/:name`, `POST /projects/:id/memory/:name/restore`, `PATCH\|DELETE /projects/:id/tasks/:taskId` (DELETE may carry `?session=archive`, see the next row), `POST /projects/:id/tasks/:taskId/approve`, `GET /models` (the model/preset catalog, read-only) and `POST /sessions/restore` (restore an archived coordinator or worker session recorded by a project) |
| Session archiving | deleting a task can archive the worker session: `DELETE /projects-api/projects/:id/tasks/:taskId?session=archive` responds `{deleted:true, session:{id, archived:true}}`; without the parameter only the task is deleted (`session:null`). The session id always comes from the task's own `childSessionId`, so a request cannot name another session; the coordinator session is 409; a worker that is still running is 409 (it is never killed implicitly); when the session is already gone the task is still deleted and `archived:false` is returned. **DSH has no way to delete a session** (the product itself says "sessions can be archived but are never deleted"), so `?session=1/true/delete/remove/yes` is rejected with 400 instead of being silently downgraded to an archive. Archiving frees **no disk space**: it hides the session from the default sidebar and refuses it further model steps, while not one byte leaves `$DSH_HOME/sessions/`. After the page's right-click **Delete**, the second stage offers **two actions**: **Delete task only** (primary, danger colour) and **Delete and archive session** (secondary, **only when the task has a `childSessionId`**); a successful archive reports "Task deleted, session archived." (a Host `archived:false` reports only "Deleted."), a 409 for a worker that is still running keeps the task and asks you to wait for it to finish, and the coordinator-session 409 keeps the Host's own wording |
| Project deletion | `DELETE /projects-api/projects/:id` with `{confirmName}` equal to the stored name and `projects_delete` (`project_id`, `confirm_name`; agents must ask the human first) erase only the project's own `project.json`, tasks, shared memory and managed worktrees/branches. A missing or mismatched name is 400; an active task or live controller is 409 `project_has_active_workers`; a memory compaction in flight is 409; a missing `workspaceRegistry` (503), an active/unarchivable worker session (409/500), or a worktree cleanup failure (500, `details.stage: 'worktrees'`) keeps the project on the board and can be retried, with successful cleanups recorded for the retry. Only after those pass is the directory renamed to a tombstone and the controllers, list cache, coordinator index and child-session index dropped; a rename failure keeps the project (`details.stage: 'remove_files'`), and an erase failure still returns `deleted: true` with `cleanup.complete: false` and a warning. Coordinator sessions, the caller's own session and sessions owned by another project are skipped and reported; session logs and workspace contents are never physically deleted. |
| Concurrency cap | 1-8 in the plugin layer (`MAX_CONCURRENCY = 8`; out-of-range values are clamped, not rejected). The 8 is **deliberately** aligned with the Host's `maxActiveSubagents` default: the plugin never admits a worker the Host would refuse. The ninth task is stopped in the plugin layer with `Concurrency limit reached (8/8 workers running)` instead of first being rejected by the Host pool and wrapped as `Could not start the worker: …`. No profile patch is needed |
| Worktree isolation | opt-in per project (`worktreeIsolation`, off by default), covered against a **real temporary git repository** (no git mock): switch off creates nothing; a non-git workspace and a missing workspace degrade with a `worktreeDegraded`/`worktreeNote` instead of failing; with the switch on, dispatch creates `<workspace>/.worktrees/<taskId>` on branch `task/<taskId>` and the worker's `cwd` and prompt point there; dispatch refuses when `.worktrees/` is not ignored; a failed start leaves no checkout behind; deleting a task removes the worktree and its branch (including a dirty worktree); archiving the project keeps its data and badge, removes cleanable worktrees (including dirty ones) and records cleanup failures instead of refusing the flag; permanent project deletion requires worktree cleanup to succeed and can retry; the setting round-trips through `projects_update` |
| Worker sidebar | column 3 takes the Threads panel shape: five fixed, collapsible groups (`running` / `review` / `waiting`=`blocked`+`failed` / `idle`=`queued` / `resolved`, with Resolved folded by default); a card is a status icon + title (single line, ellipsised) + relative time + a one-line summary + optional chips (model / task id), with no body and no controls; clicking opens the detail view (a master-detail column replacement, with a back button), and **the detail view is the conversation view**: its body is only the worker's own session (the brief was already its first message at dispatch, so it is not echoed again) and the output is that conversation's final message; **Resolve** sits at the top right of the detail view, and delete lives only in the row's right-click menu (two-step confirm; closes on outside click / Esc / scroll, follows the mouse and is clamped into the viewport). The panel head carries two glyphs at the top right: **search** (unfolds a field only when clicked, filters on the title and the one-line summary, clears when folded) and **filter** (a menu that shows or hides each of the five groups plus fold-all/expand-all, with an extra "show all groups" row when something is hidden); there is **no refresh control** — the 4s poll keeps the cards current. The detail header adds **read-only run facts** (Started / Finished / Duration, Failure reason for a failed task, Dependencies with each task's title and status or a missing-task marker); legacy tasks without stamps say Not started / Not finished, and none of these facts adds a button or task write |
| Dispatch pause | `paused` is a per-project Boolean set by project-settings PATCH or `projects_update`; the General → Threads **Pause dispatch** switch writes it and the project header + list meta show a Paused badge. While paused, dispatch returns `Project <id> is paused…` for a fresh task or continuation; the running worker keeps running and its worktree and branch stay on disk (covered against a real temporary git repository), and resuming admits a new dispatch. Pausing does not archive the project, delete data, or trigger archive/worktree cleanup. The Host test also confirms a non-Boolean PATCH value is ignored |
| Task dependencies and run facts | Host tasks accept `dependsOn` only at add time (max 20): dispatch requires every dependency to be `resolved`, refuses with blockers and statuses otherwise, and errors on unknown ids, self-reference or cycles. Client tests check the detail shows task titles/statuses, missing-task marker, no-dependencies text, start/finish times and elapsed duration, failure reason from `stopReason` (or not recorded), the running elapsed case, and legacy missing stamps. The page has no dependency or timing write control |
| Memory restore | Host tests cover `archivedFiles` metadata, single-file GET of an archived body, restore through the HTTP route and the tool, restore of duplicate logical names by `fileName` (canonical live path), 409 on a live clash, 404 for a missing file, refusal of the index and wrong methods. Restore returns `overBudget` without compacting; the next write can re-archive the older restored file when `autoCompact` is on, while `autoCompact: false` leaves it live over budget. Client tests cover the archived section, preview, restore POST, notice, live row returning, and both over-budget notices |
| Three-column layout | column 1's header holds `+` (the create dialog) and the fold glyph (`PanelLeftIcon`, the same icon as the DSH sidebar), which collapses the column to a 44px icon rail (`listCollapsed`); column 2's header holds only a gear glyph (the settings dialog), and the middle column has no tabs any more; a resizer sits between columns 1 and 2 and between columns 2 and 3 (draggable, and the arrow keys work too); column widths and the collapsed state are page-local preferences that survive a reload |
| In-conversation subtask cards | every `projects_dispatch` call from the coordinator renders a clickable task card in the conversation (the `tool.call.toolview` slot, key `projects_dispatch`): title, a read-only status pill, relative time, a resolved chip; clicking opens that task's detail view (a different project is switched first; with the page unmounted it silently does nothing). The card is display-only and issues no request of its own — its data comes from the board snapshot the page publishes |
| Data on disk | under `$DSH_HOME/projects/<id>/`: `project.json` (project + tasks), `memory/<name>.md` (live topic files), `memory/MEMORY.md` (generated read-only index), `memory/archive/` (whole topic files moved out by compaction, never injected), and `memory.bak.md` only after migrating a legacy single-file memory. Permanent deletion erases this whole `<id>/` directory (after renaming it to a temporary `.deleting-*` tombstone); workspace files and session logs live outside it. Cleaned up after testing |
| Client module | the module id, `inject`, all four slot registrations (`sidebar.panellist` / `main` / `projects.conversation` / `tool.call.toolview`) and icon rendering are covered by unit tests |
| Theme tokens | every `--dsw-*` token the page uses exists in the theme package, and there are no literal colour values |
| Settings, archiving and deletion | settings is a **dialog** (triggered by the gear glyph in column 2's header, `role="dialog"` + `aria-modal`) with a left nav of **two groups**: **General** and **Shared memory**. **General** holds the project name, the instructions, the workspace, a **Threads** section (concurrency, model, reasoning effort, the **Pause dispatch** switch and the **Worktree isolation** switch), then **archive project** and **delete project** as its last two sections. Archiving only sets a flag, keeps tasks/memory/sessions and leaves the project listed with an **Archived** badge; it needs two clicks (arm, then confirm; while armed, clicking the mask does not dismiss it; unarchiving clears the flag in one click) and removes worktrees on a best-effort basis. **Delete project** opens a modal that lists what is deleted and what is kept; the confirm button stays disabled until the typed name matches the project name exactly, submitting sends `DELETE /projects-api/projects/:id` with `{confirmName}`, and success clears the selection, closes the dialog and selects the next project (or the empty state). When the Host reports `cleanup.complete: false`, the notice shows a localized cleanup warning plus the Host's warning text instead of a clean success message. A refusal keeps the modal open with the Host's diagnostic, preserves the typed name and lets the user retry; while busy, closing is refused. **Shared memory** holds the live file list with its editor, an **Archived files** section whose previews offer **Restore file**, and the per-file preview; edits/deletes stay unavailable while a file is archived. Creating a project is a dialog too (triggered by the `+` glyph in column 1's header): name, instructions, workspace (+ choose folder), autonomy, concurrency, and cancel/create at the bottom |
| Icons | the sidebar entry is a hand-drawn **stacked-card** icon: a 24 grid, stroked (`stroke-width` 1.8, round caps and joins), `currentColor`, so it recolours with the theme; the plugin-market icon `icon.svg` follows the Host's plugin-icon convention instead: a **36 grid, filled colour, padded content** (like the Host's other plugins). The header triggers (`+` / gear / fold / search / filter) are the Host's 16-grid outline glyphs, 1.4 stroke, `currentColor` |
| Directory picking | creating a project and project settings both call `ctx.uiWorkspace.pickDirectory()` (the same native directory chooser as the Host workspace picker); it can be left empty and cleared; the actual dialog is unverified (needs a GUI session) |
| Embedded conversation | the project page declares the session sub-slot `projects.conversation` and renders a real session (composer included) with `renderFactorySlot('conversation.content', …)`; a `SessionProvider` binds the coordinator session and an error boundary catches failures; rendering is unverified (needs a GUI session) |
| UX review | an independent subagent reviewed the page against the Host's own Schedules page: 3 blockers + 9 should-fix + 4 nice-to-have, all fixed (error-colour contrast, cross-project input contamination, the missing `running` task status, the poll swallowing errors, feedback-banner placement, empty output for failed tasks, delete confirmation, the empty state's primary action, disabled archiving, focus ring, accessibility, losing edits on switch) |
| Browser rendering | **unverified**: the GUI needs a browser session token, and the verification rules say not to obtain one. A human must refresh the page and confirm the **Projects** entry appears in the left sidebar and that the page renders correctly |
| Detail-page artwork | not done (`meta.description` is enough; `icon.svg` is provided) |

### How to try

1. Refresh the DSH page (a newly installed Client module needs one refresh).
2. In the left sidebar click **Projects** → click the `+` glyph in column 1's
   header → fill in name/instructions in the dialog (workspace, autonomy and
   concurrency are optional) → create.
3. Click **Start coordinator**: the coordinator conversation appears on the
   right of the project page (a real DSH session with a composer); the board
   snapshot has already been sent and the Host's `projects:coordinator` system
   prompt section supplies the rules, so continue the conversation there and let
   it split the work into tasks.
4. Back on the project page: in manual mode, click a task row to open its detail
   view, click **Approve**, then ask the coordinator to "dispatch the approved
   tasks".
5. When a worker finishes, its task moves into the `review` group; click the row
   to see the worker's conversation in the detail view (the output is its final
   message). **Resolve** at the top right means "this task counts as done": it
   writes `status: "resolved"`, and clicking it again takes the acceptance back
   to `review`. Delete lives in the row's right-click menu: the first stage
   offers only **Delete**, the second stage offers **Delete task only** or
   **Delete and archive session** (the latter only when the task has a worker
   session).
6. Settings, archiving and deletion are all in the gear dialog in column 2's
   header: save after editing. Below **Threads** in **General**, **archive
   project** needs two clicks, keeps every task/memory/session and the project
   in the list with an **Archived** badge. **Delete project** opens a modal;
   type the exact project name to enable **Delete permanently**. A refusal (for
   example a live worker) keeps the modal open with the reason and the project
   on the board for a retry.

### How to uninstall

Disable or remove the `dsh-plugin-projects` plugin
(`@jktantan/dsh-plugin-projects`) on the Plugins page. No data is deleted — it
stays under `$DSH_HOME/projects`; delete that directory by hand if you want it
gone.
