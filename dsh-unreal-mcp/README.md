# Unreal Editor MCP

Connects DeepSeek Harness to the MCP server of the running Unreal Editor at `http://127.0.0.1:8000/mcp` over Streamable HTTP.

## Requirements

- Unreal Editor must be open on this machine with its MCP server listening on port 8000.
- The endpoint is `/mcp`; the server currently speaks MCP protocol `2025-11-25`.

## What it adds

The server publishes three meta-tools, which appear in DSH as:

- `mcp__unreal__list_toolsets` — list the editor toolsets available in the project
- `mcp__unreal__describe_toolset` — read a toolset's tools and input schemas
- `mcp__unreal__call_tool` — invoke an editor tool by name

Through them the agent can reach editor actors, assets, blueprints, materials, scenes, Niagara, Sequencer, UMG, automation tests, config settings, and Fab.

## Limitations

- While the Unreal Editor is closed, tool calls fail; the client retries automatically when the connection is lost, up to its configured reconnect budget.
- The plugin uses `failOnStartupError: true`, so if the editor is not listening when DSH starts, the plugin row fails to activate. Start the editor, then re-enable the plugin row in **Plugins** to reconnect.
- Disable or remove this plugin in **Plugins** to remove the connection.
