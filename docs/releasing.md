# Prepare and release the plugin

The plugin version is independent of Frostbyte's application version. Each release
names the companion MCP version it needs in `CHANGELOG.md`; publish it only after that
Frostbyte release is live in production.

## What needs a release at all

The hosted MCP server and the plugin reach users differently, so most Frostbyte
changes need no plugin release:

| Change | What to do |
|---|---|
| MCP tool behaviour or server code | Nothing here. Deploying Frostbyte updates every connection. ChatGPT rescans the server daily and keeps a changed tool's old definition live until the new one passes its checks |
| MCP tool added, renamed or removed | No plugin release unless the skills mention it. Edit the tool names on the Claude connector listing (claude.ai/directory/manage/frostbyte), which a reviewer approves. Frostbyte's `tests/mcp-listed-tools.test.ts` fails until its `src/mcp/listed-tools.json` matches |
| Skills, hooks, manifests or listing copy | A plugin release, below, then the platform steps for each marketplace |

Skill changes cost a ChatGPT review each time, so batch them into occasional releases
rather than one per Frostbyte patch.

## Prepare

Use Node 22 or newer, Git, zip and unzip. Install development dependencies with
`npm ci --ignore-scripts`. They are never shipped inside the plugin.

1. Merge the feature branches into a release branch and review it.
2. Choose the version deliberately. Update `openai/plugin.json`, the three compatibility
   manifests (`.claude-plugin`, `.codex-plugin`, `.cursor-plugin`), both Claude marketplace version fields and the changelog together.
   Use patch for fixes and minor for compatible additions. For an incompatible
   contract, explicitly choose a major bump and document migration; there is no
   bot restricting releases to patch/minor. The 0.x identifier migration in 0.9.0
   is documented in setup. Never change the version of already published bytes.
3. Run `npm run check`, `npm test` and `claude plugin validate .` where available.
   The pinned portable schemas are copied unchanged from agent-plugins.org 1.0.0.
   OpenAI's documented MCP server extension is validated separately because the
   portable 1.0 MCP schema currently rejects extension keys.
4. Commit source and run:

   ```sh
   npm run prepare:release -- --ref FULL_COMMIT_SHA --out /tmp/frostbyte-candidate
   ```

   This reads the immutable Git tree, uses a positive file inventory, parses YAML
   and JSON, checks assets/auth/versions, creates two archives, extracts both and
   validates their actual contents and byte checksums. It writes `candidate.json`
   and `release-notes.md`. Rerunning the same commit produces identical archives.
   The OpenAI archive excludes every local hook, compatibility token config and
   marketplace. Claude keeps its sensitive user-config token but drops the hook,
   which the Claude directory refuses from unverified organisations; marketplace
   installs from this repository keep it.
5. Review that exact receipt, notes and final inventories. Run host installation,
   authentication and natural-language cases against this candidate. A package
   parser pass does not prove an installed host works. Complete the launch sheet.

CI checks PRs and prepares downloadable artifacts on main. It has read-only contents
permission and cannot push tags or create releases. There is no automatic public
publication on merge. Main preparation is an unpublished candidate artifact, not a
public GitHub draft or marketplace submission.

## Approval and publication

Before publishing, show Thomas the exact new version/SHA, notes, asset
names/checksums and coordinated marketplace actions. Past releases follow
[historical-releases.md](historical-releases.md); its two tag mismatches stay as
published. Never force-move/delete those tags.

After merge, **prepare again at the exact remote main SHA** and obtain approval for
that receipt. A reviewed feature SHA does not automatically approve new merge bytes.
With explicit approval, the single publication trigger is:

```sh
node scripts/release.mjs publish --out /tmp/frostbyte-candidate \
  --approved-sha FULL_APPROVED_MAIN_SHA --approved-receipt SHA256_OF_CANDIDATE_JSON
```

This verifies remote main, rebuilds and compares the receipt/notes/assets, rejects a
conflicting tag, creates an immutable tag once, commits the Claude ZIP's exact files
to the `claude-directory` branch and creates the GitHub release with its exact assets. A retry preserves existing releases and stops for inspection;
it never overwrites assets or a draft. GitHub release publication does not publish
the marketplace listing. Historical backfills are separate approved actions; this
command does not infer or execute them.

## Platform updates and recovery

- **OpenAI:** use the existing submission identity through **With MCP**, hosted OAuth,
  and shared skills. Hosted tools are reviewed continuously: OpenAI scans the server
  daily, **Rescan** (MCPs → Issues) triggers one, and no ZIP is needed for tool
  changes. Skills, assets and metadata need a new ZIP (`frostbyte-<version>-openai.zip` from
  the release), a release note and a review. There is no API: upload, submit for review
  and publish are separate dashboard actions. Uploading a ZIP cancels a version still in
  review, and replacing one can reset attestations; inspect the saved draft first. Never
  cancel an in-review version without authorisation. Keep listing copy free of other AI
  assistants' names, and treat every scan finding as blocking.
- **Claude connector:** a separate listing for the hosted server. Users get server
  changes on deploy; only its listing details (tool names, copy) need an edit, which is
  reviewed. Saving the full editor during a review drops the listing back to Draft, so
  check its status after every save.
- **Claude directory:** the submission tracks the `claude-directory` branch (path
  root), which holds only released Claude packages. Its scan would otherwise hold
  every version for review over the release tooling on main (lockfile, scripts
  naming icons, credential-named variables). Scheduled/webhook scans can publish a
  passing version according to the publish setting; verify it before publishing.
  Its policy check refuses a new plugin with any image or font besides the icon, or
  text that shows one (1.9.4 was blocked for this), and any text with install or shell
  commands, `$TOKEN` variables, hook names or settings file names such as `.mcp.json`
  (1.10.1 was). So the Claude package carries only the skills, manifest, server config,
  licence and `docs/claude-directory-readme.md` as its README, and `prepare` fails if
  such text gets into any of them, skills included. After every publish, open the submission's Versions tab and
  confirm the new version passed: a refusal shows only there.
  Do not confuse the directory with Anthropic's curated `claude-plugins-official`.
- **Cursor (Grok Build since 30 November 2026):** the manifest and the publish page kept
  their Cursor names. [grok.com/marketplace/submit-a-plugin](https://grok.com/marketplace/submit-a-plugin)
  also lists plugins in Grok Bot, and the terminal app reads a separate catalogue,
  [xai-org/plugin-marketplace](https://github.com/xai-org/plugin-marketplace), which takes pull requests.
  The marketplace reads this repository (default branch) directly,
  with no archive, so `.cursor-plugin/` on main is what reviewers see. Submitting is a
  signed-in application at cursor.com/marketplace/publish, and Cursor reviews every
  update before it is listed. The manifest is in `.cursor-plugin/` because a root
  `plugin.json` would hide `.codex-plugin` from Codex. Cursor expands neither
  `${user_config.*}` nor `${PLUGIN_ROOT}`, so it has its own `.cursor-plugin/mcp.json`
  that reads `${env:FROSTBYTE_API_TOKEN}`. `npm run check` fails when its version or
  text drift from the other manifests. The Cursor files are in no release ZIP.
- **Claude Code:** custom marketplace users control refresh/auto-update. See setup.
- **Codex local:** installed copies live in the host cache. Refresh/reinstall them;
  a source checkout edit alone does not update an installed package.

Test before publishing: upload the prepared OpenAI ZIP as a draft first. OpenAI checks it
on upload, and its rules change between releases (1.10.1 was refused for missing OAuth
URLs), so a refusal found after publishing costs another version.

If preparation fails, publish nothing. Retain the last known-good revision and
receipt. If review is held, keep the live version and address the finding. Correct
a bad publication through a new version or a supported directory rollback; never
rewrite public tags or assume a source revert changes the live listing.

Official references, checked 28 October 2026 (Cursor, 11 November 2026):
[OpenAI package](https://developers.openai.com/plugins/build/plugins),
[submission](https://developers.openai.com/plugins/deploy/submission),
[OAuth](https://developers.openai.com/plugins/build/auth),
[MCP review](https://developers.openai.com/plugins/deploy/app-review),
[Claude directory](https://claude.com/docs/plugins/submit),
[Claude Code distribution](https://code.claude.com/docs/en/plugins/publish),
[Cursor plugins](https://cursor.com/docs/plugins),
[Cursor plugins reference](https://cursor.com/docs/reference/plugins).
