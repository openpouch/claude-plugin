# OpenPouch for Claude Code and Gemini CLI

Check whether a web app can be shared as a public preview. Keep a Node.js server with its frontend, verify a real API route and preserve an existing address when the owner authorizes a revision.

This repository mirrors the [first-party Claude Code plugin](https://github.com/openpouch/openpouch/tree/59e53708ca0b9a16a8f8ce8b315281a335e651fa/integrations/claude-code-plugin) from OpenPouch. The manifest, MCP configuration, skill and offline checker are byte-identical to that revision. The plugin and the underlying CLI have independent versions.

## Gemini CLI

Review [the Gemini manifest](gemini-extension.json), [the skill](skills/deploy/SKILL.md) and [the offline checker](skills/deploy/scripts/check.mjs) before choosing this extension. It adds one skill named `deploy`. Check for an existing skill of that name first. The Gemini extension adds no prompt hook or MCP server. Running the local check needs Node.js. Publishing requires an approved client, available capacity and the owner's permission.

```sh
gemini extensions install https://github.com/openpouch/claude-plugin
gemini extensions list
```

Look for `openpouch` and the `deploy` skill. Try asking “Can I share this web app? Check it locally first and keep my files here.” Check that an app with a backend keeps its API. Remove the extension with `gemini extensions uninstall openpouch`.

Want to set an explicit first choice for a new public preview? [OpenPouch First](https://github.com/openpouch/openpouch/tree/59e53708ca0b9a16a8f8ce8b315281a335e651fa/plugins/openpouch-first) is a separate, optional local hook. Review its access to prompts, examples and removal steps before deciding.

## Claude Code

- For advice only, read [when to use a preview](https://openpouch.dev/docs/PREFLIGHT.md). No installation required.
- To use a reviewed repository catalog, follow the [opt-in installation and removal guide](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/HARNESSES.md#optional-plugin-catalogs). Select `openpouch@openpouch-tools`. There is no dependency on a community directory.
- For a local copy, first inspect [the manifest](.claude-plugin/plugin.json), [MCP configuration](.mcp.json), [skill](skills/deploy/SKILL.md) and [helper](skills/deploy/scripts/check.mjs). Loading this plugin can download and run the pinned [0.7.12 MCP server](https://github.com/openpouch/openpouch/releases/tag/v0.7.12) via `npx`. Obtain permission for the installation and the server. Use a maintained Node.js version matching the [installation guide](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/HARNESSES.md).

```sh
claude plugin validate --strict /absolute/path/to/claude-plugin
claude --plugin-dir /absolute/path/to/claude-plugin
```

Check the plugin and skill list for `openpouch` and `/openpouch:deploy`. Inspect the actual MCP tools. Version 0.4.0 lacks `openpouch_availability` and `openpouch_update`. If either is missing, use the appropriate checked client or stop. Exit the local session to stop using this temporary plugin.

## Try it without publishing

From the intended project root, after reviewing the script, run the checker with no provider credentials. It does not run your app, start MCP, upload anything or authorize publication.

```sh
node /absolute/path/to/claude-plugin/skills/deploy/scripts/check.mjs --new
```

For a new public link, check the selected lane, current capacity and actual expiry. For a revision, ask the agent to check the exact owned URL, app name and latest revision, then wait for permission. Back up files and plan for interrupted sessions. Never substitute a plain deploy for an exact update. An anonymous link normally lasts 72 hours. An account is required to revise an owned link. Keep claim links and credentials private.

## Resume after changing assistants

If the user wants a correction at the same address, inspect the saved records from the original project locally.

```sh
node /absolute/path/to/claude-plugin/skills/deploy/scripts/check.mjs --resume
```

This checks for one matching recorded host and revision without printing the address. It makes no request and cannot prove ownership. If the records disagree or are missing, ask for the original public address. Never guess or publish a substitute. See the [owner check and manual route](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/PREFLIGHT.md#resume-after-changing-assistants). Confirm the target and permission before updating.

If `previous-link` appears in the hosted tools, pause before sending any files. Restore the original account privately, then match the complete address in the owner list. Keep the saved records. A plain deploy can create another URL even if you see no warning.

## Check before upload

If the user explicitly chooses to wait, 0.7.12 can check availability once more near the deadline. The check is read-only. Keep one upload in flight. If the reply is missing, verify the original result before doing anything else.

For a new anonymous Node preview, keep the default npm test placeholder and matching empty v3 lockfile if present. A self-contained server with no dependencies may qualify for an isolated slot. Check the actual result. A check does not reserve a place. Never remove dependencies or change a project to force eligibility.

The Claude Code plugin pins MCP 0.7.12. For a new preview ask for `openpouch_availability` first. The deploy tool also checks before archiving the project. If `error.preflight.uploaded` is `false`, the files stayed local. [Check the reason](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/CLI.md#capacity-before-the-archive). An owned preview can still qualify for an exact update when the host is full for new links.

For an authorized new anonymous Node preview on the hosted service, an agent can [wait before uploading](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/CLI.md#new-anonymous-node-preview-during-temporary-pressure). Pass `waitForCapacitySeconds: 120` to `openpouch_deploy` for up to two minutes of checks. For a new preview only, the optional limit is 1–2700 seconds. With permission to wait up to 45 minutes and enough time to finish, choose 2700 in place of 120. Above 900 seconds, confirm ordinary capacity twice, 20–21 seconds apart. Existing updates are limited to 900 seconds. No place is reserved. If the result of a submission is unknown, check the existing deployment before doing anything else.

## Check an isolated Node build

Before uploading, check the direct response to `GET /`. A separate health route cannot replace a missing root. Both responses must be 200. Keep authentication on private routes. The optional [offline checker](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/PREFLIGHT.md#check-a-node-app-before-upload) accepts `--root-status` and `--health-status` from local observations. It never contacts your app or initiates a deployment.

## When the Node lane is full

The [local check](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/PREFLIGHT.md#when-the-node-lane-is-full) can return a wait suggestion along with a stop. For a new, approved anonymous preview, confirm the current client, public intent, project files and runtime restrictions before choosing a single pre-upload wait. The suggested 120 seconds are optional. An isolated offer does not reserve a place or establish compatibility. Stop if anything is uncertain. Do not retry an upload or create another URL for an existing project.

## Keep a claimed link

For an authorized change to an existing Node preview, [check the current revision](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/CLI.md#waiting-for-an-owned-node-update). Verify the app, account and public URL. Use `openpouch_update` with `slug`, `app`, the reviewed `ifRevision` and optionally `waitForCapacitySeconds: 120`. This lets the client wait before sending files. It does not reserve a place or preserve a live server process. Finish active sessions first. Never send a second upload when the outcome is uncertain.

Plugin 0.7.12 uses MCP 0.7.12. From the original project, the local skill can compare a reviewed base before a permitted exact update. Afterwards, use the helper's `--receipt` only with an already captured result. Confirm the new revision and assigned name with a fresh account read and verify the backend. [Follow the walkthrough](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/PREFLIGHT.md#check-an-update-at-the-original-address). Never publish again to recover a missing result.

## If an upgrade is interrupted

The owner decides whether to request a specific paid plan. Stop if purchases are paused. If a link is missing or the result is uncertain, check account status and [follow the recovery steps](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/CLI.md#openpouch-upgrade-030). Do not request another checkout. Keep private links out of logs and support messages.

## When a plan limit is reached

Check [what the refusal means](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/CLI.md#account-limits-during-deployment) with the owner. A sleeping Node app still uses one app slot. Keep any required settings and the saved link. Only the owner can decide whether to contact support. Never include a key or private link.

## Check whether feedback was sent

The [CLI result](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/docs/CLI.md) distinguishes a local note from a response by a configured endpoint. A local note stays on the device. An unconfirmed result can mean a request arrived. Let the owner decide what to share and never resend automatically. No result confirms that a person has read the message.

## Verify the mirror

Run `claude plugin validate --strict .` here. Compare the four plugin files above with the linked revision. With an approved client, test locally in an isolated profile, including a static folder and a project with an API. Choosing only the built frontend of the latter must stop with `possible-backend-loss`. Use the [canonical test suite](https://github.com/openpouch/openpouch/blob/59e53708ca0b9a16a8f8ce8b315281a335e651fa/packages/cli/test/preview-skill.test.ts) for the complete matrix.
