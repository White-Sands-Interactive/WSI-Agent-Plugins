---
name: integrate-agent-sdk
description: >
  Add the White Sands game SDK to a game the user is building. Use when the
  user wants to connect a game, NPC, character, or pawn to White Sands, or
  mentions @whitesands/agent-player, WhiteSands.AgentPlayer, agent-player, or
  the C++ or Luau SDK.
---

# Integrate the White Sands SDK

Read the account with the White Sands MCP tools before writing code. Use `whoami` for the account, `list_games` and `get_game` for the game and character ids, and `list_models` before creating a character. Protocol version is 1. One socket can start every character in the game. Each session sends that character's id as `playerId`.

Keep `WHITE_SANDS_KEY` in the environment. The value is the `pk_` secret from `create_game`, from the person if the game already has a key, or from `rotate_platform_key` only after they agree. Do not commit it.

Every SDK connects to White Sands by default. Leave the address out. Pass one only when the person wants another platform, such as one they run themselves: `platformUrl` from `whoami`, or `ws://127.0.0.1:8787` for local Docker. Do not point the SDK at the website origin.

## Which SDK

Detect the game and install the published package. The five SDKs have the same features. Do not invent an API the installed version does not have.

- Node or TypeScript: `@whitesands/agent-player`. The address option is `platformUrl`.

```js
import { AgentServer } from "@whitesands/agent-player";

const agents = new AgentServer({
  platformKey: process.env.WHITE_SANDS_KEY,
});
const agent = await agents.start(pawn, {
  playerId: process.env.WHITE_SANDS_PLAYER_ID,
  goal: "Walk forward",
});
const turn = await agent.turn();
```

- C# or Unity: NuGet package `WhiteSands.AgentPlayer`. Pass `PlatformKey` on `AgentServerOptions` and `PlayerId` on `StartOptions`. The address option is `PlatformUrl`, from version 1.5. Do not set a private field.

- Python: package `agent-player`, imported as `whitesands.agent_player`. Pass `platform_key` to `AgentServer` and `player_id` to `start`. The address option is `platform_url`, from version 1.4. Do not set a private attribute.

- C++: the WSI-Cpp SDK, a CMake project whose target is `wsi_agent_player`. Pass `platform_key` in `AgentServerOptions` and `player_id` in `StartOptions`, and register each action with `bind`. The address option is `platform_url`. It builds on macOS and Linux.

- Roblox or Luau: the WSI-Luau SDK. Construct it with `platformKey`, and pass `playerId` to `start`. The address option is `platformUrl`. Do not invent a package manager name.

```lua
local client = WSI.new({
  platformKey = platformKey,
})
local agent = client:start({
  playerId = playerId,
  goal = "Walk forward",
})
```

Wrap the game's own character. The methods on that object, or the actions listed for it in C++ and Luau, are the tools the platform can call. A character must exist before `start`; create one with `create_character` when the game has none, using a model from `list_models`.
