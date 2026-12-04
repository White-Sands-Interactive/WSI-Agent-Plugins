---
name: white-sands-account
description: >
  Sign in to a White Sands account from Cursor, Claude Code, or Codex and read
  that account. Use when the user mentions White Sands, their account, games,
  characters, players, platform keys, models, plan, or allowance, including
  when they ask to sign in or see what the account already has.
---

# White Sands account

The coding agent signs in as the White Sands account through the plugin's MCP server. The website login stays on Auth.js. The agent never asks for the password, and a game platform key (`pk_`) is not an account login.

The plugin connects to `https://app.whitesandsint.com/api/mcp`. The host opens a browser, the person signs in on the existing login page, and the consent screen approves the agent. Key rotation is off unless they check it.

## Read the account

Call the MCP tools. Pass `gameId` explicitly.

- `whoami` returns the name, email, plan, remaining allowance, credit balance, and `platformUrl`. `platformUrl` is the WebSocket the game connects to. It is not the website origin.
- `list_games` returns games the account can access, with `id`, `name`, `role`, and `ownerName`.
- `get_game` returns characters, token usage, recent sessions, and `hasPlatformKey`. It does not return a platform key. A character `id` is the `playerId` the SDK sends on `start_session`.
- `list_models` returns models that can be assigned in that game.

If a tool says the grant is missing, the person needs to approve that scope on the consent screen. Revoke a grant from Settings, under Coding agents.

## Keys

`create_game` returns a new `pk_` secret once. Tell the person to put it in an environment variable such as `WHITE_SANDS_KEY`. Do not write it into source, and do not expect a later read to show it again.

If `hasPlatformKey` is true, ask the person for the secret they saved. Do not call `rotate_platform_key` unless they explicitly agree. Rotation disconnects running games and deletes that game's bring-your-own vendor keys. The tool requires `confirm: true`, the `keys:rotate` grant, and the game owner.
