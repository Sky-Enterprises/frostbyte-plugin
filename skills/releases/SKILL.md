---
name: releases
description: Use when the user asks about a Frostbyte release, such as what's in or left in the current one, release history, creating, completing, reactivating or deleting one, launch dates, or drafting and saving release notes.
---

# Frostbyte releases

Releases group what ships and make up the project's timeline. Change their status on purpose, never as a side effect.

## Reading

- `release_read_active` gives the current release's progress; `list_tasks` with its `releaseId` lists exactly what's left.
- `list_releases` covers history and target or launch dates. `get_release` shows one release's notes, tasks (`taskStatus` filters them) and its latest comments from the team. Read a release before changing it.
- Release names in results are links; reuse them as given.

## Changing releases

- **Create:** `create_release` with the user's name, or no `name` to continue the project's own naming. That's usually the next minor (v1.2.0 → v1.3.0), but `list_releases` is the guide: follow how the project already names hotfixes and releases over any versioning convention. `targetDate` is optional, and new releases are upcoming. To record one that already shipped, create it `completed` with a `launchDate`; `launchDate` with any other status is refused.
- **Complete:** `update_release` with `status: "completed"`, then confirm with `get_release`. It emails everyone who asked for or voted on a request it ships and left an email (portal and widget submitters, voters, and those of requests merged into it; never the reporter of a signal the team captured; up to a daily limit per project) unless the owner turned request update emails off in the portal settings (`feedback_hub_get` shows which), and those emails can't be recalled. Completing stamps today as the launch date unless `launchDate` is in the same call, which is then kept. If the owner turned on **Publish GitHub Releases**, completing also publishes a public GitHub Release with the notes and merged PRs, once per release. If `get_release` says "Publish to changelog when completed: yes" and the release has a headline or notes, completing also publishes its changelog post; mention that before you complete it. The app and REST API behave the same way.
- **Reactivate or move to upcoming:** `update_release` with `status: "active"` or `"upcoming"`. Leaving completed clears the launch date. There's only one active release, so making one active moves the current one to upcoming.
- **Correct a launch date:** `update_release` with `launchDate` (ISO 8601; `null` clears it). It's refused unless the release is completed after the call, and it sends nothing.
- **Colour:** leave `color` out when creating, and Frostbyte picks the palette colour other releases use least. Set one only when the user asks: the palette colour from the tool's description closest to what they want that `list_releases` doesn't already show, or their exact hex if they give one.
- **Delete:** `delete_release`, only under "Deleting" in `frostbyte:tasks`. Its tasks return to the Backlog and its GitHub milestone is deleted. Don't suggest deleting a completed release; it erases shipped history.

## Release notes

Draft them from what shipped (`get_release` with `taskStatus: "done"`) and show the draft in chat. Save only when asked, as `releaseNotes` and `changelogTitle` on `update_release` (an empty string clears either). Saving doesn't complete the release or email anyone. The post reaches the Feedback Portal changelog when the release is published from the app, or as it completes when `changelogAutoPublish` is on, and edits to a published release show publicly straight away. Cover and inline images are uploaded in the app, on Indie and above.

The post lists every Done task in the release unless it's hidden. `get_release` marks hidden ones "[hidden from changelog]". Before you set `changelogAutoPublish: true` (only when the user asks to publish), list the Done tasks the post will show and ask which to leave out, then send that choice as `changelogHiddenTaskIds` (it replaces the list; `[]` shows every Done task). Hidden tasks also stay out of the post's delivered requests and shipped emails.

Write for the product's users. The headline names the main change in their terms ("Recurring invoices that send themselves"), not the version. The notes open with a short paragraph on why it matters, then a `##` section per notable change, then a `## And a few more` list with bold lead-ins. Don't repeat every task: the changelog already lists them under the post. No task numbers or internal detail. "Draft, don't publish" means chat only.

A release `description` is 1–2 factual sentences on what the release covers and why, such as "Shipped the multi-token table and billing redesign. Cut Codex deep links to v1.3." Release notes drafts build on it, so keep it current. After you add tasks to a release, move them out, or create or re-plan it, read its `description`: write one if it's empty, and update it with `update_release` if it no longer matches the scope. Never silently rewrite one a person clearly wrote: propose the new wording in chat, unless the user asked you to plan or reshape the release.

## Authority

- An explicit request naming the release ("complete v1.2") is approval, so don't ask again. Ask when the target is unclear or when you're proposing the action yourself, and say what completing will send.
- Never hand a requested change back to the user as something to do in the app. If `update_release` is missing, say the connection lacks the tool; if a call fails, report its actual error. Never report success without checking the status.
- Putting tasks in a release follows "Placement" in `frostbyte:tasks`; planning several releases is `frostbyte:planning`.
