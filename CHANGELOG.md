# Changelog

## [1.10.2] — 2026-12-22

Pairs with companion MCP 1.16.0.

### Changed
- The Claude directory package is smaller: skills, manifest, server config, licence and a short README. The directory's policy check refuses commands and settings file names in any text, so the changelog and setup docs stay in the repository.
- The tasks and onboarding skills describe the upload and Codex sign-in steps in words instead of shell commands.
- The ChatGPT package declares Frostbyte's OAuth endpoints, which OpenAI now requires on upload.

## [1.10.1] — 2026-12-22

Pairs with companion MCP 1.16.0. No skill changes.

### Changed
- The Claude directory package leaves out the README's screenshots, which that directory's policy check refuses. The repository README and the ChatGPT package keep them.

## [1.10.0] — 2026-12-22

Pairs with companion MCP 1.16.0 and Frostbyte v1.26.0. Folds in 1.9.5, which was never published.

### Added
- The signals skill covers attaching evidence to a signal with `signals_add_attachment` or a single-use `signals_create_attachment_upload` link: at most 3 files a signal, none on themes, and the link stays out of chat.

### Changed
- `whats_next`, `task_start` and `dashboard_snapshot` now return the owner's Agent guidance next to Current Focus, and the tasks skill asks the agent to read it before its first write in a project.
- Task type is optional: the planning skill leaves it unset unless feature, bug or improvement clearly fits. "Other" is gone.
- On Free, signal files an agent adds share the owner's 100 MB upload limit with task attachments.
- The tasks skill covers dates for reports: `list_tasks` takes `completedSince` and shows when each Done task was done, and `get_activity` takes `since` and pages back with `before`, so a weekly summary can read the whole week.
- The tasks skill covers filtering by person: `list_tasks` takes `assignee` as `me`, `none` or a member ID.

## [1.9.4] — 2026-12-14

Pairs with companion MCP 1.14.2.

### Changed
- The docs skill no longer tells the agent to fetch docs pages from the shell. It reads them with its web tool, and links the page when it can't, so the package ships no download commands for the Claude directory's policy check.

## [1.9.3] — 2026-12-14

Pairs with companion MCP 1.14.1. No skill changes.

### Changed
- Listing copy matches Frostbyte's positioning: the simple project tracker for building software, for founders and small teams turning their product vision and user feedback into the next release. The Codex description no longer names other assistants.

## [1.9.2] — 2026-12-10

Pairs with companion MCP 1.14.1 and Frostbyte v1.25.0.

### Changed
- Free no longer caps signals or people, so the signals and tasks skills drop the 20-signal rule and `signals_capture` never reports a limit.
- The tasks skill covers Free's new 100 MB limit on task attachments: when an upload is refused, stop and pass the upgrade on rather than deleting attachments to make room.

## [1.9.1] — 2026-12-10

Pairs with companion MCP 1.14.0.

### Changed
- Project stages are idea, mvp, launched and maintenance. Growth is folded into Live (`launched`), so the planning skill no longer offers it.

## [1.9.0] — 2026-12-09

Pairs with companion MCP 1.13.0 and Frostbyte's redesigned Feedback Portal and User Signals.

### Added
- The signals skill covers `signals_merge` for duplicates (votes, linked tasks and comments move to the request it repeats) and the optional `publicReason` on `signals_decline`, which portal visitors see under Not planned.
- Themes group related requests that aren't true duplicates: `signals_capture` with `kind: "theme"`, then `signals_theme_add` and `signals_theme_remove`. Themes never show on the portal, and linking a task to a theme links every request in it. `signals_list` takes `status: "themes"`.
- `signals_reply` posts a public team reply on a portal request, optionally pinned, and emails the requester and commenters. The agent writes it only from your words, and offers it when a linked task is finished.

### Changed
- `signals_dismiss` is now `signals_decline`, matching Decline in the app. The old name is gone.
- `signals_set_status` replaces `signals_mark_reviewed`. It sets a signal with no live task to Under review, Planned, In progress or Shipped, from any status; Planned and In progress email the people who asked or voted, so the agent confirms first. A linked task's progress still wins.
- `signals_list` takes the Signals page's tabs as `status`: new (default), reviewed, planned, in-progress, shipped, closed, themes or all. Saved for later is gone; saved signals moved to Under review.
- Signal types are bug, feature and feedback. Observation is gone: a pattern across several signals is a theme, and a one-off note is feedback.
- `signals_update` with `hiddenFromPortal: false` can show a signal the team captured on the portal; it never names the reporter. Themes never show.
- Free no longer caps open releases, so the agent can plan as many releases ahead as you like. The tasks and planning skills drop the two-open-release rule.
- `signals_get` shows the status visitors see, whether the signal is on the portal, demand (votes and distinct reporters), voters' reasons and the request's portal comments.
- Completing a release emails everyone who asked for or voted on a shipped request and left an email, not only the submitters. Starting a task linked to a request, or planning it, can email that request's people once per stage.

## [1.8.1] — 2026-12-07

Pairs with companion MCP 1.12.0. No skill changes.

### Fixed
- The ChatGPT listing describes Frostbyte without naming other AI assistants, which OpenAI's plugin checks flag.

## [1.8.0] — 2026-12-07

Pairs with companion MCP 1.12.0 and Frostbyte's new In Review and Cancelled task statuses.

### Added
- When the work ends in a pull request, or you asked to check it first, the agent completes the task with `status: "in-review"`. That hands it to In Review with the usual summary instead of marking it Done, and leaves open subtasks as they are. Work committed locally still completes as Done.
- The agent picks up feedback on an In Review task with `task_start`, which moves it back to In Progress.
- The agent cancels a task only when you ask, the same care it takes reopening a Done task, and never cancels a task that looks obsolete or duplicated.

### Changed
- The notes skill reads the latest handoff from `dashboard_snapshot` or `whats_next`. In MCP 1.12.0, `get_project` names the newest handoff in one line instead of returning it in full.
- `list_tasks` active tasks now include In Review, and `task_complete` refuses a cancelled task as well as a Done one.
- With **Move tasks with pull requests** on, the tasks skill describes the new pull request moves. A PR that closes its task moves it to In Review when it's ready for review, and back to In Progress when it becomes a draft, closes unmerged or gets a request for changes. A PR that only mentions a task moves it to In Progress and leaves it there. The agent still hands a task over with `task_complete` after opening its PR, so its summary is recorded even when GitHub already moved the task. Because GitHub doesn't let you request changes on your own PR, it uses `task_start` to pick feedback back up.

## [1.7.1] — 2026-12-03

Pairs with companion MCP 1.11.0, which carries project roles in its tool descriptions. No skill changes.

### Fixed
- The Claude directory package leaves out the maintainer release notes, which the directory's validator refused in 1.7.0.

## [1.7.0] — 2026-12-03

Pairs with companion MCP 1.10.1, whose server instructions and `session_end` description carry the same wrap-up check for apps without the plugin, and with Frostbyte project roles (owner, admin, member, viewer), whose MCP tools enforce the same rules as the skills.

### Added
- When you finish a task or feature, write a handoff or wrap up, the agent checks whether the board reflects the work. If it doesn't, it asks once whether to update Frostbyte and says exactly what would change. It never syncs without your yes, and skips the offer when `task_complete` already ran or GitHub moved the task.
- In Claude Code installed from this repository, a Stop hook backs that up: once per session in a linked repo, when the transcript shows file edits or commits but no Frostbyte writes, it asks the agent to make the offer. It reads only the local transcript and `.frostbyte.json`, makes no network calls and is left out of the Claude directory build.

### Changed
- Setup docs: Codex in the ChatGPT desktop app adds the plugin from **Plugins → Add → Add a marketplace**, then connects under **MCP servers**. The Codex CLI shares that setup. ChatGPT's custom MCP server steps add **Create as a plugin**.
- Skills know about project roles: admins can use `update_project` like the owner, see reporter details and turn the public roadmap on, and onboarding lets them set product context.
- A viewer's agent reads and advises without retrying refused writes, and planning gives a viewer's plan in chat instead of writing it.
- Viewers can't be assigned tasks. When `create_task` or `update_task` refuses a viewer in `assignedTo`, the agent says an owner or admin can make them a member and asks before writing the task without them.

## [1.6.0] — 2026-11-23

Pairs with companion MCP 1.10.0, which adds `task_clear_blocker` and keeps a blocker when a task moves between To Do and In Progress.

### Changed
- The tasks skill says when to block a task (only for something the user or someone else must resolve, with a reason saying what would unblock it) and when not to (anything you can work around, or waiting on review).
- It unblocks with `task_clear_blocker` once what was missing arrives, even when it isn't resuming yet, uses `task_start` when it resumes, and reads a task's blocker before starting it.

## [1.5.8] — 2026-11-23

Pairs with the Frostbyte server change, live 23 November, that shows the task room left in `get_project` on capped plans. Companion MCP stays 1.9.5.

### Changed
- Setting a project up from the repo brings over open work only and asks before bringing finished work over as Done. It counts the plan first and, when it won't fit the owner's task limit, says so in the proposal instead of stopping partway.
- Setup docs: Claude chat adds the connector from **Plugins → Add → Add custom connector**, and a new Claude Desktop (Code tab) section connects through that same connector, with the plugin as optional automatic tracking added from **Add marketplace**.

## [1.5.7] — 2026-11-19

Pairs with companion MCP 1.9.5, whose registry listing carries the same description. No tool changes.

### Changed
- Descriptions and the README say what Frostbyte is now: the project tracker for software built with agents. What's Next is described as reading back your open work, led by the release and priorities you set.
- When the onboarding skill sets a project up from the repo, it looks through the project's folders if the README, docs and plan files don't say enough to describe the product or name its main parts, matching the site's setup prompt.

## [1.5.6] — 2026-11-19

Pairs with companion MCP 1.9.4, whose `feedback_hub_get` prints the portal's submit URL.

### Changed
- The signals skill knows the portal's submit URL, so when the user wants their own app, game or form to send feedback into Frostbyte, the agent wires a POST from the person's device and notes that titles and descriptions are public.

## [1.5.5] — 2026-11-18

Pairs with companion MCP 1.9.3.

### Changed
- `whats_next_dismiss` and `whats_next_restore` take `kind: "setup"` with the row's `id` (`release`, `product` or `areas`), so the agent can dismiss or restore the owner's setup rows when asked.
- The releases skill knows `get_release` now ends with the release's latest comments, so the agent reads what the team said about a release before changing it.

## [1.5.4] — 2026-11-18

No MCP change.

### Changed
- The ChatGPT listing no longer names other AI assistants in its description, which OpenAI's review flags.

## [1.5.3] — 2026-11-18

Pairs with companion MCP 1.9.1, which marks `create_release`, `session_end` and `task_add_blocker` destructive.

### Changed
- The Claude directory package no longer ships the SessionStart hook, which the directory refuses from unverified organisations. The onboarding skill still grounds the session from `.frostbyte.json`. Installs from this repository keep the hook.

## [1.5.2] — 2026-11-17

Needs Frostbyte with companion MCP 1.9.0.

### Changed
- The releases skill knows a changelog post can publish itself as the release completes (`changelogAutoPublish`), and says so before completing one that will.
- Before turning that on, the agent lists the Done tasks the post will show and asks which to leave out, then saves the choice as `changelogHiddenTaskIds`. `get_release` marks hidden tasks "[hidden from changelog]".

## [1.5.1] — 2026-11-17

Pairs with the Frostbyte release that asks for short points in `session_end`'s description and shows them as lists. No MCP version change.

### Changed
- Session handoffs put each part's bold label on its own line with short bullet points under it, one fact or step per point, so the app shows each part as a list.

## [1.5.0] — 2026-11-17

Ships with Frostbyte 1.19.0. No MCP change.

### Changed
- Setting up an empty project from the repo now fills in the product context and creates areas for the main parts of the product straight away, from what the README and docs say, then shows what it set and asks for changes. A plan in the repo still becomes a proposed first release that waits for your yes, with each task in its area. With no plan, it asks whether you want to plan a first release now rather than assuming you do.
- The setup offer comes once for any linked project with no tasks and no areas, not only when the repo has a TODO.md or build plan.

## [1.4.0] — 2026-11-15

Needs Frostbyte with companion MCP 1.8.0.

### Added
- The tasks skill attaches screenshots and files the user shares to the task they relate to: `task_create_attachment_upload` with `curl` when the agent has a shell, `task_add_attachment` (base64) when it doesn't.

### Changed
- The manifests and README describe Frostbyte with the current positioning.
- Session handoffs name tasks by their link or as `FB-<n>`, so the app links them.

## [1.3.0] — 2026-11-16

Ships with Frostbyte 1.18.1. No MCP change.

### Added
- The agent sets up an empty project from your repo. Ask it to, or, when the linked project has no tasks and the repo has a TODO.md, build plan, Backlog.md or `.beads`, it offers once. It reads the README and plan files, proposes a first release and the Backlog, and creates them after your yes. The first release is made active when none is, so What's Next ranks its tasks. Titles are copied exactly, done states, priorities and notes carry over, and your files are never edited or deleted. With no plan in the repo, it asks what you want to ship first instead of inventing one from the code.

### Changed
- The notes skill no longer makes its own offer to move a `buildplan.md`; the onboarding offer covers it, so the agent offers once.

## [1.2.0] — 2026-11-12

Needs Frostbyte with companion MCP 1.7.0. Publish only after that release is live.

### Added
- A notes skill. The agent writes a session handoff with `session_end` when it stops with work unfinished or you ask it to wrap up, and the next session reads it back from its first look at the project. Lasting context, such as architecture, goes in up to five project notes with `list_notes`, `get_note` and `write_note`. The agent offers once to move a local `buildplan.md` into releases and tasks.
- A Cursor plugin manifest (`.cursor-plugin/plugin.json`) so Frostbyte can be reviewed for the Cursor Marketplace. It reuses the same skills and connects to the same hosted MCP server. In Cursor the token comes from the `FROSTBYTE_API_TOKEN` environment variable, because Cursor doesn't read Claude Code's token prompt.
- `npm run check` now validates the Cursor manifest and fails if its version, text, logo or MCP configuration drift from the other manifests.
- Setup and the README cover Grok: add Frostbyte as a custom connector, then sign in.

### Changed
- `session_end` writes a handoff the next session reads, not an end-of-session line in the activity feed. The project keeps the last three.
- The agent knows a signal imported from another tool can be corrected like a manual one until it's on the portal, except its reference.

## [1.1.0] — 2026-11-06

Needs Frostbyte with companion MCP 1.6.0.

### Changed
- Commits and pull requests name the task as `FB-42`, and branches are named after it (`fb-42-…`). Frostbyte now reads `#42` as GitHub issue or PR 42, so the agent never writes a bare `#42` for a task.
- The agent knows that with Move tasks with pull requests on, an opened PR starts its task and a merge into the default branch completes it.
- The agent can link a pull request, issue or commit to a task with `task_link_github`, and `get_task` shows a task's linked PRs, issues and latest commits.
- Free plan limits match Frostbyte's: 250 tasks across the owner's projects, Done included, and 2 open releases per project. Reopening a Done task no longer counts against the cap; reopening a completed release can.
- The agent knows completing a release also publishes a public GitHub Release when the owner turned that on.

## [1.0.2] — 2026-11-04

### Changed
- The ChatGPT listing no longer names other AI assistants or mentions plans and pricing, which the ChatGPT plugin directory doesn't allow in descriptions.
- Companion MCP 1.5.6 marks starting and completing a task as hard-to-undo changes, and updating a signal as reaching the public Feedback Portal.

## [1.0.1] — 2026-11-04

### Changed
- The Claude directory listing now has keywords and links Frostbyte's terms of service.
- The Claude directory now reviews only the released Claude package, published to the `claude-directory` branch, instead of the whole repository and its release tooling.
- The ChatGPT package now includes the demo recording reviewers watch, and two review test cases are reworded for reviewers outside the team.

## [1.0.0] — 2026-11-04

### Changed
- The Claude, Codex and ChatGPT listings now say what Frostbyte is and what the plugin lets your agent do.
- Plan and price answers come from the live pricing page, never from cached search results.
- 1.0.0 is the first version submitted to the Claude directory and the ChatGPT plugin directory. Existing installs need no changes and there's nothing to migrate.

## [0.9.4] — 2026-11-03

### Added
- A support skill: questions about contacting Frostbyte go to Contact support, Book a demo, the Feedback Portal or support@getfrostbyte.dev. The agent never submits a form or sends an email without your say-so.

### Changed
- The agent knows an owner can turn off shipped emails for their Feedback Portal, so completing a release doesn't always email submitters.
- When the agent links a task to a public portal request and the public roadmap is on, it asks whether to show the task on the roadmap.
- The agent connection is on every Frostbyte plan, Free included. Listings, setup help and the onboarding and planning skills no longer say Indie or higher is required, and connection help drops the Free upgrade message.
- New areas and releases get the palette colour the project's other areas or releases use least, so the agent leaves the colour to Frostbyte unless you ask for one. When you do, it picks the closest colour from Frostbyte's palette and avoids one that's already taken. `list_areas` and `list_releases` now show each colour, and create and update results say which colour was set.
- The agent can pass a task number (`FB-360` or `360`) anywhere it needs a task, so a task you name by number no longer needs a lookup first.
- New release names follow the project's own history, including how it names hotfixes, rather than a fixed versioning rule.
- The agent now sees your Current Focus when it checks what's next or starts a task, and weighs it without treating it as permission for work you didn't ask for.

### Fixed
- Codex connects again. Codex 0.165 read the ChatGPT package's `plugin.json` and `mcp.json` at the repository root, couldn't parse its MCP config and loaded no Frostbyte tools. The ChatGPT package now lives in `openai/` (the release script still puts it at the root of its ZIP), so Codex reads `.codex-plugin/`. The plugin now signs in with OAuth: run `codex mcp login frostbyte` after installing. To use a token instead, add your own `frostbyte` server with `codex mcp add … --bearer-token-env-var FROSTBYTE_API_TOKEN`; it replaces the plugin's sign-in and keeps its skills.

## [0.9.3] — 2026-10-30

### Changed
- Release notes are now a changelog post: the agent drafts a headline (`changelogTitle` on `update_release`) as well as the notes, opening with why the change matters instead of repeating every task. Cover and inline images are added in the app, on Indie and above.
- The agent keeps each release's description current. When it adds tasks to a release, moves them out or plans one, it writes a missing description or updates one that no longer matches. It suggests new wording in chat instead of rewriting a description you wrote, unless you asked it to plan or reshape the release. Frostbyte's release notes draft now builds on that description.

## [0.9.2] — 2026-10-29

### Added
- A planning skill: break a goal into tasks, plan one or more releases, organise the backlog or shape the product brief. The agent proposes the plan in chat and writes it only once you approve, with every task placed in its release or the Backlog.
- A docs skill: questions about how Frostbyte works are answered from the live docs (`/llms.txt` and each page's Markdown) instead of from memory.
- Release notes: the agent drafts them from what shipped and saves them to the release only when asked.
- The agent can show or hide a task on the public roadmap when asked.
- Skills now cover every Frostbyte MCP tool: `get_activity` for recent changes, `session_end` for work no task captured, `update_project` for the pitch and product brief (owner only, on request), and `feedback_hub_get` for Feedback Portal settings.

### Changed
- Completing a release keeps a `launchDate` passed in the same call (a backdated launch) and otherwise stamps today; `launchDate` on a release that isn't completed is refused.
- The agent explains Free plan limits instead of retrying, including the new cap on reopening a Done task, and knows `completionPolicy` is needed to finish a task with unchecked subtasks.
- Connection help covers a deleted account (its tokens stop working), an unverified email, and losing access when you leave or are removed from a project.
- Plugin listings and setup help point to Connect your agent and to Settings → Connections.
- Every skill is rewritten to be shorter, about a third less in total and nearly half for tasks, so less of your agent's context goes on instructions. Shared rules (placement, deleting, plan limits) live once in the tasks skill, skill descriptions are tighter, and an outdated server-version note is gone.

### Fixed
- Commit and PR guidance now uses `#42`, the reference Frostbyte's GitHub integration actually links, instead of `FB-42` and branch names.
- Before deleting an area or release, the agent counts done tasks too, and restores a release suggestion with the right `kind`.

## [0.9.1] — 2026-10-29

### Changed
- Release instructions say who gets an email when a release ships: portal and widget submitters only, up to a daily limit per project.

## [0.9.0] — 2026-10-28

### Added
- Works in ChatGPT and Claude chat as well as Claude Code and Codex. Chat sessions pick a project by name; no repository link needed. The ChatGPT package signs in with OAuth instead of a token.
- "What should I work on next?" now reads your personal What's Next recommendations, and you can dismiss or restore one.
- "Assign it to me" works, using your own member ID from the project (needs Frostbyte MCP server 1.5.1).
- Skills cover the full Signals review flow: list by section, correct a captured signal, mark it reviewed with no task, unlink a task, and permanently delete test or spam signals when asked.
- An icon and privacy policy link for the plugin directories.

### Changed
- When you name a release or area, the agent puts the task there for real and reads it back to check, instead of mentioning it in the notes.
- Tasks stay In progress until the agreed checks or requested review are done, not just when the code is written. The agent never ships a release on its own.
- An explicit request ("create a task", "complete v1.2") counts as approval, so the agent doesn't ask again.
- The grounding hook parses `.frostbyte.json` properly (with jq or Python 3) and ignores a malformed file.
- Shorter README and setup guide.

### Breaking
- The Claude Code plugin is renamed from `Frostbyte` to `frostbyte`. Reinstall `frostbyte@frostbyte-plugin` and enter your API token again.

## [0.8.1] — 2026-10-18

### Fixed
- Release instructions now treat an explicit request to complete a named release as authorization to call `update_release`, explain reactivation, and distinguish a missing tool or failed call from an action the user must perform manually. Removed the incorrect claim that agents cannot reverse release status changes.

## [0.8.0] — 2026-10-13

### Added
- Paired with Frostbyte MCP server 1.4.0: tool results now link tasks, releases and areas into the app (`[FB-42](…/tasks/…)`), and the server tells clients to reuse them. The `frostbyte:tasks`, `frostbyte:releases` and `frostbyte:areas` skills say the same, so agents name a task, release or area in a reply as a clickable link that opens it in Frostbyte. Links use your own username, so they only open for the token's owner. Commit messages and PR titles keep the plain `FB-<n>`.

## [0.7.0] — 2026-10-12

### Added
- Skills now cover the new Frostbyte MCP tools: `update_task` with `releaseId: null` / `areaId: null` to return a task to the Backlog or clear its area; `launchDate` on `create_release` / `update_release`; and `delete_area` / `delete_release` alongside `delete_task`.
- A "Deleting" section in the `frostbyte:tasks` skill: deletion is allowed only after the user says yes in chat, never on the agent's own initiative, and only after listing exactly what will go.
- Agents can read files attached to tasks and signals. Paired with the Frostbyte MCP tools `get_task_attachment` and `signals_get_attachment`, and attachment listings in `get_task` and `signals_get`. The `frostbyte:tasks` skill now has an "Attachments" section: check them when a task mentions a screenshot, mockup or other visual, fetch only what the task refers to, and ask the user to describe the file if the client can't display it. Works the same in Claude Code and Codex, since both load the same skills.
- A `frostbyte:signals` skill covering the signals tools that no skill described: capture what a user reported without asking, read the queue and attachments, and leave linking or dismissing a signal to the founder. Matches how the in-app Frostbyte agent behaves.
- The `frostbyte:tasks` skill now mentions `task_add_blocker` and `tasks_list_blocked`.

## [0.6.2] — 2026-10-03

### Changed
- Token copy now points at Settings → AI agents → Connect your agent (the web app no longer has a "Generate token" button). The README install line uses `Frostbyte@frostbyte-plugin` to match the manifest name.

## [0.6.1] — 2026-09-30

### Fixed
- The `frostbyte:tasks` skill referred to task implementation notes as `agent_context`; the MCP parameter is `agentContext`. It now uses the real name and notes that implementation notes render markdown in the Frostbyte web app.

## [0.6.0] — 2026-07-14

### Removed
- **`endpoint` user config removed from the Claude Code manifest.** Frostbyte is a hosted product; prompting every user for an API endpoint override at install time (default `https://getfrostbyte.dev`) served no purpose for the vast majority of installs and only added onboarding confusion. `.mcp.json`'s `url` is now hardcoded to `https://getfrostbyte.dev/mcp`, matching how the Codex manifest already worked. Anyone testing against a local/self-hosted instance (there is no endpoint config for either client) now edits the `url` in `.mcp.json` or `.codex-plugin/mcp.json` directly in a local clone — see the README's "Contributing" section.

## [0.5.0] — 2026-07-14

### Changed
- **Breaking: plugin identifier capitalized.** `name` in the Claude Code manifest is now `"Frostbyte"` (was `"frostbyte"`), fixing the lowercase, icon-less listing in Claude's Connectors UI — Claude Code's plugin schema has no separate display-name or icon field, so `name` is the only lever and it doubles as the install identifier (`enabledPlugins` key `Frostbyte@frostbyte-plugin`). Existing installs will need to re-enable the plugin and re-enter their API token after updating; the Codex manifest is untouched since it already had `interface.displayName: "Frostbyte"` separate from its lowercase `name`.

## [0.4.4] — 2026-07-14

### Changed
- **Context-lean reads.** Paired with Frostbyte MCP server 1.3.0: `list_tasks` now defaults to active tasks only (todo + in-progress, 25 per page) and supports `status`, `releaseId`, `areaId`, and `search` filters, so agents no longer pull every done task into the session. `feedback_hub_get` and `get_feedback_submission` return compact formatted summaries instead of raw JSON documents.
- The `frostbyte:tasks` skill gained a "Fetch only what you need" section: keep the active-only default, scope with filters, reserve `get_task` for tasks being acted on, and answer project-status questions via `dashboard_snapshot`.
- The `frostbyte:releases` skill now points agents at `list_tasks` + `releaseId` for remaining-work questions.
- **Leaner tool surface.** `task_check_subtask` and `task_update_subtask` merged into `task_edit_subtask` (`action`: check / uncheck / set-text); `task_delete_subtask` stays separate so destructive actions keep their by-name approval gate in the in-app agent. Feedback-hub administration (`feedback_hub_enable` / `feedback_hub_disable` / `feedback_hub_update_settings`) moved out of the MCP surface — manage the hub in the web app. Fewer schemas means less context spent before the first tool call.
- **One-call session grounding.** `dashboard_snapshot` now includes in-progress task titles (with `FB-<n>`) and active-release progress, and the default first page of `list_tasks` names the active release — no separate `release_read_active` call needed at session start. `task_spawn_subtasks` returns the created subtask ids so ticking them off later needs no re-fetch.
- `get_release` accepts a `taskStatus` filter and `get_project` a `maxReleases` cap (both default to the previous unbounded behaviour); `dashboard_snapshot` no longer duplicates its payload as structured output.

### Fixed
- `get_task` now returns subtask ids (and per-item completed state), which the subtask tools require but previously had no way to obtain. It also returns the `FB-<n>` task number the commit-linking guidance references, plus blocker reason when set; `list_tasks` lines include `FB-<n>` and a `[blocked]` marker.

## [0.4.3] — 2026-07-02

### Changed
- `frostbyte:tasks` now draws a sharper line between automatic and offered writes: lifecycle transitions on existing tasks (`task_start`, `task_spawn_subtasks`, `task_log_decision`, `task_complete`) happen automatically without asking, while creating a new task stays a single light inline offer. Releases remain manual; areas still confirm the name.
- Brevity guidance tightened across the `tasks`, `releases`, and `areas` skills — short imperative task names, 1-2 sentence descriptions and completion/release summaries — matching the same guidance now carried in the server's MCP tool schemas.

### Fixed
- Codex marketplace packaging now uses `source: "url"` with `url: "./"`, matching the repo-root plugin layout Codex indexes for installable plugins.
- Codex MCP config now uses the required top-level `mcpServers` wrapper and a non-hidden `.codex-plugin/mcp.json` file.

## [0.4.2] — 2026-06-12

### Added
- Re-exposed `task_log_decision` in the `frostbyte:tasks` skill and README. The tool is fully implemented on the server (it appends an append-only decision record to a task's activity feed, surfaced in the task modal and the project activity timeline), so 0.4.1's "planned but not yet integrated" note was inaccurate — agents now know to call it for non-trivial design decisions worth auditing later.

## [0.4.1] — 2026-06-12

### Fixed
- **MCP server never connected on Claude Code.** `.mcp.json` lived in `.claude-plugin/`, but Claude Code resolves the manifest's `mcpServers` path relative to the plugin root (and auto-discovers `.mcp.json` there) — so the server config was never found and no `frostbyte` tools loaded. Moved `.mcp.json` to the plugin root. The Codex manifest now points explicitly at `./.codex-plugin/.mcp.json` so it doesn't pick up the Claude-format file at the root.
- Grounding hook no longer walks above the repo boundary: the `.frostbyte.json` search stops at the first directory containing `.git`, so a stray link file in `$HOME` can't ground unrelated repos.
- Grounding hook parses `.frostbyte.json` with `jq` when available; the no-`jq` fallback now takes the *first* `projectId` occurrence instead of the last.
- Skill frontmatter `name` fields now match their directory names (`tasks`, `releases`, `areas`, `onboarding` — surfaced as `/frostbyte:<name>`); cross-references between skills updated to the real invocation names.
- README: corrected repository layout, local-testing instructions for Codex (no `endpoint` config — edit `.codex-plugin/.mcp.json` directly), token re-entry steps, and the "agent never calls Frostbyte tools" troubleshooting row (check `/mcp` first).

### Changed
- Grounding instruction softened: agents fetch the task list when beginning implementation work rather than "before other work", and are told to degrade gracefully (mention it once, keep working) when the `frostbyte` MCP tools are unavailable. The `frostbyte:tasks` skill carries the same tools-unavailable rule.
- Removed `task_log_decision` from skill and README tool lists — the tool is planned but not yet integrated on the server.
- `endpoint` config description now warns against a trailing slash (the MCP URL is built as `${endpoint}/mcp`).

## [0.4.0] — 2026-06-12

### Added
- `.frostbyte.json` convention — a committed repo-root file (`{ "projectId": "..." }`) linking a repo to a Frostbyte project. Optional `"grounding": false` pauses grounding while keeping the link.
- Session grounding hook (`hooks/frostbyte-grounding.sh`) — on SessionStart, walks up from the working directory to the nearest `.frostbyte.json` and tells the agent which project it is in. Fail-safe: any error exits silently. Bundled for Claude Code via `hooks/hooks.json`; Codex users register the same script via `~/.codex/hooks.json` (see README).
- `frostbyte-onboarding` skill — when a repo is unlinked, offers to create a new Frostbyte project (fresh codebase) or link an existing one (established codebase), then writes `.frostbyte.json`. Always asks first.
- `frostbyte-tasks` skill: auto-tracking policy for grounded sessions — start the obvious task, propose a task when work is big enough, subtask work that fits an in-progress task, complete on finish. Areas: best-fit existing, create only when nothing fits. Releases: never auto-created. Stale/invalid links are surfaced, never silently ignored.

### Fixed
- `frostbyte-areas` and `frostbyte-releases` skills referenced MCP tool names that don't exist on the server (`area_list`, `area_create`, `area_read`, `area_update`, `release_list`, `release_read`, `release_create`, `release_complete`, `task_update`). Corrected to the real names (`list_areas`, `create_area`, `update_area`, `list_releases`, `get_release`, `create_release`, `update_release`, `update_task`).

## [0.3.1] — 2026-05-05

### Added
- `frostbyte-tasks` skill: instruct agents to include `FB-<task-number>` in commit messages and PR titles. Frostbyte's release audit uses this to auto-link commits to tasks on the Dashboard with no extra MCP call.

## [0.3.0] — 2026-05-04

### Removed
- `SessionEnd` hook (and `hooks/` directory). Incompatible with Claude Code 2.1.x plugin schema, and `mcp_tool` was never a supported hook type. Skills carry the policy instead — agents call `task_complete` directly. Reliability backstop revisited only if cold-session tests show it's needed.

## [0.2.0] — 2026-05-04

### Added
- `frostbyte-releases` skill — release lifecycle: create, activate, complete, and read active release
- `frostbyte-areas` skill — area CRUD for grouping and re-scoping tasks within a project
- `CHANGELOG.md` and `.gitignore`
- README "Repository layout" and "Contributing" sections

### Changed
- README "What the plugin gives you" expanded to enumerate every skill and the `task_log_decision` tool

## [0.1.0] — 2026-05-03

### Added
- Claude Code plugin manifest (`.claude-plugin/plugin.json`) with OS-keychain-backed `api_token` prompt
- Codex plugin manifest (`.codex-plugin/plugin.json`) reading token from `FROSTBYTE_API_TOKEN` env var
- Shared MCP server config pointing to `https://getfrostbyte.dev/mcp`
- `frostbyte-tasks` skill — task lifecycle: start, complete, spawn subtasks, log decisions
- `SessionEnd` hook — calls `frostbyte:session_end` when the AI client session closes so the Dashboard activity card stays populated even if the agent skips `task_complete`
- Claude Code marketplace entry (`.claude-plugin/marketplace.json`)
- Codex marketplace entry (`.agents/plugins/marketplace.json`)
