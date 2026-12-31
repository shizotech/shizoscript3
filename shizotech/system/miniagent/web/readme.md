# web/ — the web interface of a node

Served by `web_ui.shio` when a node runs with `--web` (`shz miniagent --node --web`). Plain
HTML / CSS / JS, no build step and no CDN: the pages work without internet.

```
web/
├── index.html, dashboard.js/.css   the page: nodes › workspaces › sessions in the sidebar, chat / tasks / architecture
├── chat/                           legacy standalone chat page (retained on disk, denied at /chat)
├── tasks/                          legacy worker-pool page (retained on disk, denied at /tasks)
├── architecture/                   the architecture graph (served, embedded by the Architecture tab; /api/workspaces/<id>/architecture/..., ../architecture_spec.md)
│   ├── graph.js                    SVG renderer, layout, editing, side panel
│   └── style.css
├── components/
│   ├── nodeapi.js                  fetch helper: the {ok, data} envelope, the API token (X-Api-Token), NodeApi.at(<node id>)
│   ├── icons.css                   the fa-* icon classes as inline SVG masks (no Font Awesome download; the shared invite page CSP allows their data: masks)
│   ├── minimd.js                   small Markdown renderer + highlight.js stand-in for the chat
│   ├── theme.css                   colours and base styles
│   └── utils.js                    helpers of the legacy pages
└── cow_lays_eggs.html              the secret egg
```

## How the page works (dashboard.js, #1015)

* **Every node through one helper.** `NodeApi.at(id)` gives `get / post / put / del / url` for
  a node: the one the page comes from (`'local'`) directly, another one under
  `/api/nodes/<id>` (its node passes the call on over ShizoNet). Every call of the page takes
  the node of the thing it works on, so a remote node needs no special code. A page opened
  with `?node=<id>` (the architecture frame of a remote workspace) uses that node for the
  plain `NodeApi.get(...)` calls.
* **No timer, no redraw.** For its own node and the node of the open workspace the page holds
  one long-poll `GET /api/live?since=<rev>&wait=20000&workspace=<id>`; another opened node is
  asked every 5 s (a browser has six connections per host). The answer has the sessions with
  their status, the stats and four counters (`tree_rev`, `goals_rev`, `notifications`,
  `peers_rev`); the page reloads only what a counter says has changed.
* **Patch, never rebuild.** `reconcile(parent, items, keyOf, create, update)` keeps the element
  of a key that is still there, makes one for a new key and removes one that went;
  `setHtml` writes `innerHTML` only when the text differs. The tree, the task cards and the
  All tasks view are drawn with it. A view that is cleared and filled again flashes and loses
  scroll and focus, which is what the 2 s task refresh did before.
* **The chat is a list of items** (`user`, `text`, `reasoning`, `tool`, `report`, `error`,
  `notice`), the same for the three sources: finished turns from `chat_history` (chat.json),
  the running turn from `turn` of `GET /api/sessions/<id>`, live events from the SSE stream
  starting at `turn_seq`. Reasoning deltas of one block are one item whose line shows the
  sentence being thought; a tool call is one item with its state. Both open on a click
  (`fillDetail`: the body is made when it is opened): the whole reasoning, every parameter of
  the call and the result; the square opens the same in a window with a copy button. The
  text of a long transcript is drawn 160 items at a time ("Show earlier"). The live stream is bounded too: while the chat is at the bottom the pane keeps at most 320 items (960 if scrolled up), moves older finished ones to `chat.earlier` (at most 800 kept), so a turn or session that runs for hours does not grow the DOM without limit. On a long transcript only the latest 800 undrawn items stay in memory; older items beyond that window are not kept in the page.
* Markdown of a streaming answer is rendered at most every 70 ms (the whole block again per
  token was quadratic); the chat follows the stream only while it is at the bottom, otherwise
  a button to jump down shows.
* An `EventSource` that the server closed would reconnect by itself with the **old** `since`:
  the page closes it on error and opens a new one with the current position.
* A session started somewhere else (a gateway, a scheduled goal) appears through the live
  feed; opening it works the same. A finished session that is continued elsewhere comes back
  to life in the open chat (the feed says it runs; the page takes the new turn from the
  stream instead of reloading the whole transcript).

Notes for changes:

* An empty list arrives as `{}` (ShizoScript json): turn API lists into arrays before
  using them (`Array.isArray(x) ? x : Object.values(x || {})`).
* With `--api-token` every `/api/` call needs the token; `NodeApi` asks once and keeps it
  in `localStorage` (`?token=<t>` in the URL sets it as well).
* The API is documented in `../node_api.md` (node) and `../architecture_spec.md` (graph).
* The session SSE URL is `/api/sessions/<id>/stream?token=<t>&since=<seq>`. EventSource cannot
  send headers, so the token is accepted as a query value; `since` stops the page from
  replaying the history it already rendered. The route sets `Content-Type: text/event-stream`.
* Selecting a session loads the newest transcript chunk from `chat.json` (via `GET /api/sessions/<id>?history_max_bytes=4194304&history_view=web`) with `chat_history_total` / `chat_history_offset` / `chat_history_more`, then starts the stream at the latest sequence. The older items come from the node on "Show earlier" (`history_before`), so a long transcript (images, huge tool results) does not time out over ShizoNet. `history_view=web` drops image / audio payloads the page does not draw and clips very long text; the complete history is still available without those parameters. The bounded `session.json.events` window is only a live/replay buffer, never the chat transcript; when the turn ends it is folded to one delta event per reasoning / text block, not hundreds of token deltas, and terminal session files loaded at startup are folded and persisted.
   A terminal `done`/`failed` report is rendered from the session's `report` (or the `done`
   event) even when `chat.json` already contains the final assistant text; switching away and
   back therefore keeps the finalize report bubble.
* The worker serializes and retries `chat.json` saves after every turn and at tool starts; a
  transient save failure emits a warning instead of killing the session.
* The dashboard hides miniagent's synthetic `<---SYTEM MESSAGE--->` finalize reminder prompts;
  they are internal context, not user messages.
* On restart the session manager loads the saved `session.json` files from each workspace's
  `.megamind/sessions/`; sessions that were running are marked stopped.
* A workspace that already has a legacy `.agentspace/architecture.json` gets it copied into
  `.megamind/architecture/architecture.json` when the workspace is created.
## Workspace dashboard (issues #907, #1015)

The sidebar is a tree: nodes (this one first, a gateway as a row without children), under a
node its "General" workspace and the registered ones, sub-workspaces and sessions below them.
A click on a node or a workspace toggles only its own branch; open branches and the selection
are remembered in the browser (`localStorage`). Sessions are opened only when clicked. `+`
on a workspace focuses the composer: the session is created by its first prompt.
Session streams resume from the latest sequence and the manager drains buffered agent output before
restarting a child process, preserving the final delta and terminal event. Each worker saves the model's
chat transcript to `.megamind/sessions/<id>/chat.json` after a turn and imports it on the next spawn, so
new prompts continue the session conversation. Sessions, architecture and tasks live under that
project's `.megamind/`. A new prompt interrupts the running turn. Removing a workspace stops and
deletes its sessions automatically; its project files stay on disk, and sub-workspaces must be removed first.
API contract: `../workspace_spec.md`. The architecture tab embeds `architecture/` for the pan/zoom,
node editing and layout controls, scoped to the selected workspace (and node). The graph refreshes explicitly
and polls every 10 seconds only while a worker job is active; it does not poll while idle.
Normal-mode turns finish after one agent task; Loop mode retries until
its goal is reported finished or failed. Per-session `low` / `medium` / `high` reasoning effort is
persisted and applied to every worker turn; changing it in the composer persists immediately through
`POST /api/sessions/<id>/effort`, and the selector is not reset by status/token updates.
New dashboard one-off tasks are active manual goals queued through the scheduler (a title that
is taken gets a number), while a session switch only replaces the browser's event stream and
never stops the worker. The task form is a sibling of `taskContent`, so a task update leaves an
open form and its typed values intact. The separate `tasks/` worker-pool page is a legacy page
denied at `/tasks`; the dashboard's Tasks tab uses the workspace goal/task API instead.

The fixed **ALL NODES** row sits above every real node (`all_nodes: true` in `/api/nodes`). Its `+`
opens the node-group dialog (`#workspaceGroupField` checkboxes of real nodes, the folder field
hidden); a created group workspace shows a `group` badge and the grouped node names, starts a
`meta` orchestrator session on the first prompt and hides the Architecture tab (no board). The page
talks to its API through the same node prefix (`/api/nodes/all-nodes/api/...`, including the session
stream); all node-group list requests and the proxy are unchanged for regular nodes.

Settings are per node (the select at the top of the dialog): the session limit, the
Telegram gateway (`GET / PUT /api/gateway`; the token field is write-only, the status and the
last log lines of the gateway process refresh while the dialog is open) and the model endpoints
(`GET / POST /api/endpoints`, `PUT /api/endpoints/active`, `DELETE /api/endpoints/<name>`): an
endpoint is a model config file in `Configs/miniagent/modelconfigs/<name>.json`; the active one
is used by every new session. The endpoint UI shows an active-endpoint summary and endpoint cards
with Use / Edit / Delete; the add/edit form keeps the filename fixed while editing, offers
`Save` and `Save & use`, and lets an edit keep, replace or clear a saved token. The first endpoint
activates automatically and editing the active endpoint re-applies it. With `--node --web` the
console setup is skipped — the node starts without an endpoint, sessions are refused with
"No model endpoint configured" and Settings opens automatically so one can be added. Tokens are
write-only in the API.
The selected endpoint is persisted in `Configs/miniagent/active_endpoint.json`; restarting the
node without `--config` loads it. A selected name whose endpoint file is gone is ignored and
the default endpoint is used (Settings opens if no endpoint exists). The startup log prints
the config file that was actually loaded.

The **Share** button in a workspace header opens `#shareDialog` (`share.shio`): enable the
workspace invite link `/share/<token>/`, choose public or login-gated access, copy the read-only
link (proxy `/share/<token>/` from a public HTTPS server to the node's localhost HTTP server),
manage username/password accounts (`Set password` fills the username; account actions also save
the current access choice), save settings, or regenerate the token while keeping the selected
mode. The login page posts with the cookie enabled and redirects to `/share/<token>/`; `GET /login`
also redirects there once authenticated. The shared page
is detected from `/share/<token>` in `location.pathname` (`components/nodeapi.js`): all API calls
use the invite prefix, a `401` in login mode goes to the login page, and `body.share-mode` hides
the workspace controls, Settings and other workspaces; the Tasks and Architecture tabs stay available
and use the same workspace API (goals, scheduled prompts, task stop, architecture graph) through
the share prefix. The server
filters every response, so other workspaces never leave the node. Scheduled prompts (#1114): the
**Schedule** button in the composer opens `#scheduleDialog` (in N hours, or a date/time picker);
scheduled prompts appear as Scheduled cards in the Tasks tab and can be cancelled; the backend
fires them at the due epoch second (`workspace_spec.md`).

## Look (2026-11-17)

One stylesheet, `dashboard.css` (colours in `components/theme.css`): dark metal, amber, the
hazard stripe on the sidebar, the LINK / BUSY / WARN lamps in the top bar (`updateLamps()`
toggles `on`: LINK = the live feed of this node answers, BUSY = a session generates, WARN = a
session asks a question or a node stopped answering). The former three layers
(`ui.css`, `dashboard.css`, `industrial.css`) overrode each other and were replaced by it;
`prefers-reduced-motion` switches the animations off. The sidebar toggle is always in the top bar
(click it to reopen a collapsed sidebar); phone width (≤ 900 px) makes the sidebar an overlay
behind that menu button. At that width the composer keeps its controls on one row when they fit and
wraps them when they do not: the "Reasoning" label text is hidden (the select keeps its aria-label),
the buttons get tighter padding, and the Send button is pushed to the right edge and never clipped
by the viewport. The app height follows `100dvh` where supported, so the composer stays above the
mobile browser's address bar / toolbar.

Testing the page without a model: a scripted OpenAI-compatible endpoint, two nodes with
`--data-dir` (the one with `--web` started first, so it owns the ShizoNet port and sees the
other) and headless Chromium are enough; what was checked that way is in the PR of #1015.

`web_ui_protect` denies the legacy standalone `/chat` and `/tasks` pages but serves `/architecture/`
because the dashboard's Architecture tab embeds `architecture/index.html`.
* The agent's internal compaction/handover run is not shown in the chat: `miniagent` suppresses
  its deltas and resets the stopped state after the handover, so a session turn shows one real
  answer, not the handover draft plus a second answer. A `done` status `failed` with "Agent was
  stopped during its run." is the old compaction bug, not an intentional stop.

* A goal with `dry_run: true` says so on its card in the Tasks tab ("Dry run: the prompt is written to history.md, no worker starts"). **Activate** / **Resume** clears that policy (through `clear_dry_run: "yes"` on the status route) before moving it to active; the scheduler then dispatches a worker instead of writing only a prompt to `history.md`.* A task/session accepted while every session slot is busy is shown in the **Queued** section of the Tasks tab; it starts FIFO when a slot frees, and the section label says it is waiting for a free session.

## Scheduled prompts (#1114)

The composer has a Schedule button (`#btnSchedulePrompt`): it opens a dialog to pick "in N hours" or a date and time (local). The prompt is POSTed to `/api/workspaces/<id>/scheduled-prompts` with `due` (epoch seconds) and the session id; the workspace's `PromptScheduler` persists pending prompts in `<workspace>/.megamind/scheduled_prompts.json` and sends them when the clock reaches `due` (into the session if it still exists, otherwise as a new session with origin `schedule`). Pending prompts show in the Tasks tab under Scheduled with a Cancel action (`DELETE /api/workspaces/<id>/scheduled-prompts/<prompt_id>`); a restart fires overdue prompts once.

## Prompt attachments (#1150)

The composer's **Attach** button (`#btnAttachFiles` → hidden `#promptFiles`, multiple file input) queues files for the next prompt. Selected files show as removable chips above the composer actions (`state.composerFiles`, up to 24 files / 24 MB total; `FileReader` turns them into base64 JSON). They travel with both `POST /api/workspaces/<id>/sessions` and `POST /api/sessions/<id>/prompt` (and with scheduled prompts), so remote nodes and the shared invite view use the same path; the HTTP request limit is raised to 48 MB for the base64 payload.

The backend (`SessionManager`, `ws_save_attachments`, `ws_attachment_prompt`) decodes each prompt's attachments into one temp directory in the workspace: `<workspace>/.megamind/tmp/uploads/<batch>/<safe-name>`. The prompt text sent to the worker gets an `<attachments>` block appended with each original name, MIME type, byte size, image/file kind and the workspace-relative temp path. Images are additionally sent in the protocol prompt entries as `{path, image: true, image_type}`; the workspace agent reads them and calls `miniagent.inject_image(raw_image, image_type)` before its turn (multiple images supported; `inject_visual_prompt` stays compatible). Non-image files stay on disk as workspace paths the model can read with its file tools. Images are also on disk at the same temp path and shown as image entries in the metadata block.

## Sent-file downloads (send_file)

A `file` event of a session (a worker's `send_file(path, caption)`) records the file on the session (`files`: id, name, workspace-relative path, bytes, caption; persisted in `session.json`) and carries the `id` in the event. The session header above the chat (`#sessionFiles`, `renderSessionFiles`) lists the recorded files as download buttons (`#sessionFiles .session-file`), and the live file notice in the chat has a Download button too (`#chatMessages .notice-download`). Both call `downloadSessionFile(fileId)`: `api(node).get('/api/sessions/<id>/file?id=<file-id>')` asks the node of the session for the file freshly (through `/api/nodes/<id>/api/...` over ShizoNet for a remote node, and through the invite prefix on a shared page), turns the base64 JSON `data` into a `Blob` and downloads it with the original file name. The file is never cached in the browser, so every click downloads the current bytes from the node's workspace disk and the files remain available after the turn ended and after reloading the session. A missing file or unknown id toasts the node's error.
