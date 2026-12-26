# Projects

A project board for DeepSeek Harness. A project holds one goal: standing
instructions, a workspace, a shared memory file, and a board of tasks. One
coordinator session plans and dispatches; every task runs as a worker subagent
with its own context, and its final message lands on the task for review.

The npm package and DSH module identifier remain scoped as
`@jktantan/dsh-plugin-projects`. The plugin's display title in DSH's Plugins
list and detail header is separate: it comes from `meta.title` in the exported
[English](locale/en.json) and [Chinese](locale/zh.json) locale files, where
it is **Projects** in English and **项目** in Chinese. The scoped identifier
still appears in the detail page's package and component metadata: it is the
installed module identity used to resolve and load the package, not the
display title. Install and manage the bundle under
`@jktantan/dsh-plugin-projects`.
DSH caches this metadata after loading it; if the title was changed while DSH
was running, restart DSH (refreshing the page alone keeps the cached title).

## Install

The package is a DSH bundle. `package.json` declares `dsh.bundle.patch`
(`cordis.patch.yml` inserts the Host plugin row) and `dsh.client` (the Client
module is discovered from the same package), so one installation provides both
halves.

### Current availability

**This fork is not published yet.** The planned npm package name is
`@jktantan/dsh-plugin-projects` (version `0.3.2`); it does not exist on the npm
registry today. The fork's changes have not been pushed to GitHub either, and
the public repository has no `v0.3.2` tag or release yet, so its default branch
still points at the upstream snapshot.

Use the local-checkout method below for now. The npm and GitHub instructions
are kept under [After release](#after-release-not-yet-available) for reference
only and must not be treated as working install commands until the fork has
been pushed, tagged `v0.3.2` and published to npm.

### From a local checkout (available now)

Using a local checkout that contains this fork (on this machine, the repository
root), pass its absolute path as the `target` of `plugin_manager` with
`action: "install_bundle"` — or open **Plugins**, choose **Add plugin** →
**Install a third-party plugin**, and enter the same absolute path:

```
target: "<absolute path to this checkout>"
```

A directory install is a `link:` dependency, so `files` does not filter what
runs: edit the sources in place and the next reload picks the changes up.

A newly installed Client module needs one page refresh before the **Projects**
entry appears. Disabling or removing the bundle leaves every project on disk.

### After release (not yet available)

> **Not yet available.** Nothing below can be installed or run as-is until the
> fork changes are pushed and the package is published to npm under
> `@jktantan/dsh-plugin-projects`. These are the planned post-release
> instructions, not a claim that the package or tag exists now.

#### From npm (planned)

Once published, ask the agent to run `plugin_manager` with
`action: "install_bundle"` and `target` set to the package spec:

- `@jktantan/dsh-plugin-projects` — the `latest` dist-tag, so the install takes
  the newest release.
- `@jktantan/dsh-plugin-projects@0.3.2` — an exact version, when you want to
  lock it.

A registry install is the easiest to upgrade: the Host records the version it
installed, and the Plugins page compares it with the registry and offers
**Update** when a newer release exists. The profile then lists
`@jktantan/dsh-plugin-projects` in `dsh.profile.bundles` and records the exact
version in its `dependencies`:

```json
{
  "dsh": { "profile": { "bundles": ["@jktantan/dsh-plugin-projects"] } },
  "dependencies": {
    "@jktantan/dsh-plugin-projects": "0.3.2"
  }
}
```

#### From GitHub (planned)

Once the fork is pushed and a release tag exists, ask the agent to run
`plugin_manager` with `action: "install_bundle"` and `target` set to the
repository spec:

- `github:jktantan/dsh-plugin-projects` — the default branch's current commit.
- `github:jktantan/dsh-plugin-projects#v0.3.2` — a release tag. Pin a tag to
  lock the version.

There is no clone and no build step: the Host installs the package and selects
the bundle. The profile then lists `@jktantan/dsh-plugin-projects` in
`dsh.profile.bundles` and records the spec in its `dependencies`:

```json
{
  "dsh": { "profile": { "bundles": ["@jktantan/dsh-plugin-projects"] } },
  "dependencies": {
    "@jktantan/dsh-plugin-projects": "github:jktantan/dsh-plugin-projects#v0.3.2"
  }
}
```

From the Plugins page after release, choose **Add plugin** →
**Install a third-party plugin** and paste the same npm or GitHub spec, or the
absolute path of a local checkout.

## Update

**Updates are not available yet.** The npm and git install flows described
below are the planned post-release behavior; they cannot work until the package
is published to npm and the fork's commits and tags are on GitHub (see
[Current availability](#current-availability)).

After release, a git install is pinned to the ref it was given: `#v0.3.2` stays
that release until you ask for another one, and a spec with no ref follows the
default branch's current commit. An npm install is pinned too:
`@jktantan/dsh-plugin-projects@0.3.2` stays that version, and a bare name
installs whatever `latest` was at install time. To upgrade:

1. **npm install**: open **Plugins** and the bundle's page. Its **Versions**
   section lists the newer releases the registry has, and **Update** replaces
   the installed version while keeping the bundle selected — the version
   discovery a registry install adds. Without the page, remove the bundle first
   — `plugin_manager` → `remove_bundle` with
   `target: "@jktantan/dsh-plugin-projects"` — then install the new version:

   ```
   target: "@jktantan/dsh-plugin-projects@0.3.2"
   ```

   The removal is not optional: with hot reload, `install_bundle` refuses a
   package that is already installed (`already-installed`).
2. **git install**: install the newer ref — the same `plugin_manager` →
   `install_bundle` call with the new tag in place of the old one:

   ```
   target: "github:jktantan/dsh-plugin-projects#v0.3.2"
   ```

   `v0.3.2` stands for the release you want; passing `#main` follows the branch
   instead of a tag. The Plugins page's **Update** action does the same when it
   is offered for a git install. If the profile reports that the bundle is
   already installed, remove it first, as in the npm step, then install the new
   ref.

`plugin_manager` → `list_plugins` shows what is installed. After an upgrade,
reload the plugin when the Host half changed (the Plugins page asks for a
restart when the profile has no hot reload) and refresh the page when the
Client half changed. Projects, tasks and shared memory are not touched by an
install, an upgrade or a removal: they live in `$DSH_HOME/projects/<projectId>/`.

## Where it lives

- Left sidebar: a **Projects** entry (a stacked-card glyph drawn on a 24 grid
  with `currentColor` strokes) opens the project page. The plugin-market icon
  (`icon.svg`) follows the Host's plugin-icon convention instead: a 36 grid,
  filled colour, and padded content.
- The page is three columns: **projects** | **main conversation** | **executors**.
  - Column 1 lists projects. The `+` glyph in its header opens a create dialog
    (name, instructions, optional workspace, autonomy, concurrency); the
    panel-left glyph collapses the column to a narrow icon rail, and the two
    column edges are draggable (both widths and the collapsed state are
    remembered locally).
  - Column 2 is the project's coordinator conversation: the real DSH chat with
    its composer. **Start coordinator** creates the Session and sends the board
    snapshot; the coordinator rules themselves are a **system prompt section**
    the Host renders on every step, so a plugin upgrade reaches an existing
    Session and the conversation cannot dilute them. If a start fails after
    retaining a Session, the page releases it and restores the previous binding
    before reporting the error. The embedded conversation is keyed per Session,
    so a failed one does not leave the next Session stuck on its fallback. The
    gear glyph in this column's header opens a
    **settings dialog** with a left nav of two groups: **General** (project
    name, instructions, workspace, **Threads** — concurrency, model and
    reasoning effort, the **Pause dispatch** and **Worktree isolation**
    switches — then **archive project** and **delete project**) and
    **Shared memory**. Archiving takes two clicks (arm, then confirm; the mask
    does not dismiss it while armed); it only sets a flag, keeps the data and
    leaves the project in the list with an **Archived** badge, while removing
    its worktrees on a best-effort basis. Deleting a project is permanent and
    requires typing its exact name in a confirmation dialog; active workers or
    an unfinished cleanup refuse the deletion with a diagnostic and can be
    retried. Unsaved instructions or memory edits are
    never dropped silently: closing settings, closing the memory editor or
    switching groups asks first, and a write in progress keeps the dialog open.
    Memory previews and editors ignore a late response after the dialog is
    closed, the file is reopened, or the project is switched. Turning
    **Pause dispatch** on refuses new task dispatches and marks the project
    **Paused** in its title and in the project list. It does not interrupt
    workers that are already running or remove their worktrees; turning it
    off lets new dispatches through again.
  - Column 3 is the Threads panel: five collapsible groups (running, ready for
    review, waiting on you = blocked + failed, idle = queued, resolved — folded
    by default). The panel head carries two glyphs: **search** (unfolds a field
    that filters on title and summary, and clears when folded again) and
    **filter** (show or hide each of the five groups, plus fold-all/expand-all).
    There is no refresh control; a 4s poll keeps the cards current. Rounds never
    overlap, a hidden tab pauses polling and catches up when visible, and a
    response for a project already left is ignored. A card is a
    status icon, the title (single line, ellipsised), a relative time, a
    one-line summary and optional chips (model, task id) — no body text, no
    controls. Click a card to open its detail view in the same column: the
    executor's own conversation, with a back button. The task brief is not
    repeated there — it is already the first message of that conversation, and
    the worker's final message is the output. **Resolve** sits at the top right
    of the detail view; **delete** lives only in the card's right-click menu
    (two-step confirm). The detail header also shows **read-only run facts**:
    the start and finish time, the elapsed duration (including the time so far
    for a running task), the **Failure reason** from `stopReason` for a failed
    task (or that none was recorded), and the **Dependencies** list with each
    task's title and current status — an id with no matching task is marked
    **Missing task**. A task without stored timestamps says **Not started** /
    **Not finished** instead of inventing a time. These facts do not add any
    task-writing control to the page.
- Each `projects_dispatch` call in the coordinator conversation renders as a
  clickable task card: title, read-only status pill, relative time and a
  resolved chip. Clicking it opens that task's detail view (switching projects
  first when needed). The card is display-only and never writes task state.
- The agent gets nine tools: `projects_list`, `projects_create`,
  `projects_update`, `projects_get`, `projects_add_task`,
  `projects_update_task`, `projects_memory`, `projects_dispatch` and
  `projects_delete`. `projects_delete` takes `project_id` and `confirm_name`
  equal to the project name; the agent must confirm with the human first.
  `projects_get` returns the tasks plus an **index** of the shared memory
  (section titles and sizes), not the memory text; read one section with
  `projects_memory`.

## The loop

1. Click the `+` glyph in the first column's header (or call
   `projects_create`). The dialog takes a name, the instructions, an optional
   workspace, autonomy and concurrency. **Choose folder** opens the Host's own
   directory chooser (the same dialog the workspace picker uses), and a project
   with no folder inherits the coordinator session's directory. Then click
   **Start coordinator**: the page creates the project's coordinator Session,
   binds it to the project, sends the board snapshot into it, and shows the
   conversation beside the board. The rules are not in that message: they are a
   system prompt section the Host renders for this Session alone.
2. The coordinator splits the goal with `projects_add_task` and dispatches with
   `projects_dispatch`. Dispatch returns immediately; the coordinator stays
   responsive.
3. Each worker receives the project instructions, an **index** of the shared
   memory (section titles and sizes, not the text — it reads the one section it
   needs with `projects_memory`) and the task brief, runs in the project
   workspace, and appends durable findings to the shared memory through
   `projects_memory`.
4. When a worker settles, its final message becomes the task output and the
   task moves to **Ready for review**. The human accepts it by toggling
   **Resolve** in the task detail view. `status` is a single enum and `resolved`
   is one of its values: Resolve writes `status: "resolved"`, and toggling it
   again sends the task back to `review`. There is no separate `resolved`
   boolean. To send work back or add a follow-up, say so in the main
   conversation and let the coordinator derive a new task. Deleting a task is in
   the row's right-click menu (two-step confirm).

## Autonomy and Threads

- **Manual** (default): a task needs human approval on the page before the
  coordinator may dispatch it. This is the approval point.
- **Auto**: the coordinator dispatches without waiting.
- **Concurrency** — the first field of the settings dialog's **Threads**
  section — caps how many tasks run at once (1-8). It is deliberately aligned
  with the Host's own subagent pool (`maxActiveSubagents`, default 8), so the
  plugin never admits a worker the Host would reject: the ninth task is refused
  in the plugin with `Concurrency limit reached (8/8 workers running)`.

**Pausing dispatch** is a per-project switch in the same **Threads** section.
When `paused` is true, `projects_dispatch` refuses to start a fresh worker or
continue a task, and says to resume dispatch first; tasks already running are
not interrupted and their worktrees are not removed. The setting is available
through `projects_update` as well. The coordinator can still add and update
tasks, and archival or permanent deletion keep their own rules. This is not a
global pause across projects and has no notification or reporting policy.

**Task dependencies** are stored as `dependsOn` (task ids, up to 20) and can
only be set when the task is added, through `projects_add_task`'s `depends_on`.
The Host tools do not expose editing the list on an existing task. At dispatch,
every dependency must be `resolved` (accepted by the human); a dependency still
`review` or `queued` does not count, and the refusal names each blocker and its
status. An unknown id, a self-dependency or a dependency cycle is an error and
no worker starts. The page shows the list read-only in task details; it offers
no control to create or change dependencies.

## Data and limits

- Data lives on this machine under `$DSH_HOME/projects/<projectId>/`:
  - `project.json` — the project and its tasks.
  - `memory/<name>.md` — the live shared memory, one topic file per section.
    Workers and the page get an index of it; the text is read one file at a
    time. A legacy single-file `memory.md` is migrated on first touch and kept
    as `memory.bak.md` for manual recovery.
  - `memory/MEMORY.md` — the generated, read-only index of the live topic files.
  - `memory/archive/` — whole topic files moved out by auto-compaction. They are
    never injected into a prompt, but remain readable with `projects_memory`
    (`action: "read"`) and are listed after the live index by `action: "index"`.
    The page's **Shared memory** list shows them separately as **Archived**
    files; opening one allows **Restore file** (or `projects_memory` with
    `action: "restore"`). A restored file moves back into the live memory and
    index. If several archived files share a logical name, pass the disambiguating
    `fileName`; restoring over a live file of that name is refused with 409.

  Deleting the plugin does not delete any of it.
  Frontmatter written with either LF or CRLF line endings is read the same way;
  rewrites use LF.
- **Writes and concurrency**: project and memory mutations are serialized
  in-process per project (and per memory file before taking the project lock),
  so concurrent task edits, dispatches, worker settlements and memory appends do
  not overwrite one another or bypass the concurrency gate. This is not a
  cross-process lock: do not run two Host processes against the same data
  directory. Data files are replaced by a 0600 temporary sibling that is written
  and fsynced before the rename; transient Windows rename contention is retried
  with backoff, and a failed write removes its temporary file and leaves the old
  file in place (parent-directory fsync is best-effort where supported). An
  unexpected server failure returns `{error: "internal_error", requestId}` and
  logs the details under that id instead of exposing server paths to the page;
  controlled validation and service errors keep their actionable messages.
 - **Permanent project deletion**: `DELETE /projects-api/projects/:id` with a
  JSON body `{ "confirmName": "<exact project name>" }` removes the project
  record, its tasks and its shared memory after the name matches (trimmed).
  It also removes the managed worktrees and their `task/<id>` branches. It
  never modifies or deletes the workspace directory, and it never physically
  deletes session logs: each worker session recorded by the project is
  archived on a best-effort basis through `workspaceRegistry`, while the
  coordinator session, the caller's own session and sessions owned by another
  project are left untouched and reported as skipped. A 409 refuses while a
  project has active workers or a memory compaction is in flight; archive
  failures (missing registry or an active/unarchivable session) or worktree
  cleanup failures keep the project on the board with `details.stage` and can
  be retried. Only after those steps succeed is the project directory renamed
  to a tombstone outside the board and erased; the project disappears from the
  list, API, coordinator index and worker settlement index immediately. If
  erasing the tombstone fails, the response is still `deleted: true` with
  `cleanup.complete: false` and a warning, because the board no longer exists.
  The page shows that warning instead of its clean-deletion notice, and
  `projects_delete` prints it; the leftover tombstone still needs manual removal.
  The same operation is available to agents as `projects_delete` with
  `project_id` and `confirm_name`; agents must ask the human first.
- **Continuation and restore limits**: dispatching a follow-up records the task
  as running before delivering the message. A refused delivery restores the
  previous settled state; if that state cannot be written, nothing is delivered
  and no fresh worker is started in its place. `POST /projects-api/sessions/restore`
  only restores a session id recorded as a project's `coordinatorSessionId` or a
  task's `childSessionId`; any other id returns 404 `session_not_found`.
- **Sessions are archived, never deleted.** DeepSeek Harness has no way to
  delete a session — its own UI says sessions can be archived but are never
  deleted. Deleting a task can archive its worker session with
  `DELETE /projects-api/projects/:id/tasks/:taskId?session=archive`; the route
  only ever touches that task's own `childSessionId`, refuses the coordinator
  session and a worker that is still running, and
  `?session=1|true|delete|remove|yes` is rejected (400) rather than silently
  downgraded to an archive. Archiving frees **no disk space**: it hides the
  session from the default sidebar and refuses it further model steps, while
  `$DSH_HOME/sessions/` keeps every byte. The page's delete menu offers both:
  right-click a task row, choose **Delete**, and the second stage offers
  **Delete task only** and **Delete and archive session** (the latter only when
  the task has an executor session). A successful archive reports "Task
  deleted, session archived."; a 409 — the worker is still running — keeps the
  task on the board and asks you to wait for it to finish.
- **Failed coordinator starts clean up best-effort.** If starting a fresh
  coordinator creates a Session but retaining it, binding it to the project, or
  queueing the first board message fails, the page releases its reference and
  tries to restore the previous `coordinatorSessionId` first. Only when this
  attempt created the Session, no prompt was confirmed delivered, and the
  project is known not to reference it does the page call
  `uiWorkspace.archiveSession(id, { stopActivity: true })`. A missing archive
  API or a rejected archive call is swallowed, so the original start error stays
  visible and the start button remains available; if the binding rollback
  fails, the page deliberately skips archiving. This is still archival, not
  deletion: an archived Session is hidden from the default sidebar and refuses
  further model steps, but its bytes stay in `$DSH_HOME/sessions/`. Existing
  coordinators and successfully started ones are never archived by this cleanup.
- **Auto-compaction**: after a memory write, once the total live memory exceeds
  the project's `memoryBudget` (default 64000 characters, clamped to
  4000–200000) and `autoCompact` is not false, the Host moves the oldest whole
  topic files into `memory/archive/` until the live files fit 60% of the budget.
  Files are never split and the newest one always stays. It verifies the move
  and rolls back (restoring moved files and rebuilding the index) on any
  mismatch, so nothing is silently dropped; a single-flight guard and the
  project write lock keep compaction from interleaving with other mutations.
  Turn it off per project with `autoCompact: false` to keep the memory append-only.
  **Restoring does not start a compaction itself.** If the restored file pushes
  the live total over `memoryBudget`, the restore response reports
  `overBudget: true` and the page says so; with `autoCompact` on, the next
  memory write or append triggers compaction and the older restored file may be
  archived again. With `autoCompact: false` it stays live over budget and no
  automatic compaction runs; re-enable the setting and the next memory write
  starts the usual over-budget check. Archived files remain whole and are never split.
- **Per-task git worktree isolation** (opt-in, off by default): the project
  setting `worktreeIsolation` — a boolean, settable with `projects_update` —
  gives every task its own checkout at `<workspace>/.worktrees/<taskId>` on
  branch `task/<taskId>`, and the worker's `cwd` points there, so two workers of
  the same project cannot overwrite each other's files. The workspace must be a
  git repository that **already ignores `.worktrees/`**: dispatch refuses with an
  actionable error instead of leaving an untracked directory in `git status`, and
  a start that fails after creation removes the checkout it just made. The
  worktree is **kept after the worker settles** — the human reviews it and merges
  it, nothing is merged automatically — and is removed together with its branch
  when the task is deleted, on a best-effort basis when the project is archived,
  and as a required step when the project is permanently deleted (a failed
  cleanup keeps the project and can be retried). When the workspace is not
  a git repository (or is missing), isolation degrades instead of failing: the
  worker runs in the shared workspace and the task records why in
  `worktreeDegraded` / `worktreeNote`. **Pausing dispatch does not trigger any
  of that worktree cleanup**: running workers keep their checkouts and branches,
  and resuming dispatch finds them still in place.
- Workers are in-process subagents. Unloading the plugin aborts pending dispatch
  and continuation hand-offs (and cancels further settlement writes); a turn the
  subagent service has already accepted may keep running until the process exits.
  There is no cloud execution in this version. Project-level **pause dispatch**
  exists now, but three planned features are still missing: **scheduled or
  event-triggered runs**, a **global pause / reporting policy** (a pause across
  projects plus notification frequency), and an **output library** (task outputs
  and workspace files collected on the page).
- Project instructions are capped at 16000 characters; each task output keeps
  the last 4000 characters of the worker's final message. Task briefs are capped
  at 8000 characters: appending a paragraph that would exceed the cap (or is
  itself longer) is rejected with `brief_too_long` and leaves the brief unchanged.
  A project file already containing more than 200 tasks fails loudly with
  `project_too_many_tasks` instead of being silently truncated.
- The worker route is a project setting (`model`, `reasoningEffort`,
  `agentPreset`) with the same fields overridable per task; empty means inherit,
  falling back to the Host default.

## Design

[docs/DESIGN.md](docs/DESIGN.md) is the design note: the capability comparison
against Claude / Cursor Projects, the prototype architecture, the Host and
Client extension points it builds on, the gaps that need infrastructure rather
than a plugin, and the verification status.

## License

MIT — see [LICENSE](LICENSE). The upstream copyright notice and permission notice
are retained verbatim, with the fork's copyright line added below them:

> Copyright (c) 2026 dsh-projects contributors
> Copyright (c) 2026 jktantan

## Credits

This project is a fork of [fatwang2/dsh-projects](https://github.com/fatwang2/dsh-projects),
which is published under the MIT License. Thanks to its contributors for the
original implementation and documentation.
