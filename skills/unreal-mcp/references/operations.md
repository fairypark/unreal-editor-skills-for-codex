# Unreal MCP operations and recovery

## Console commands

| Command | Purpose |
|---|---|
| `ModelContextProtocol.StartServer [port]` | Start the server, optionally on another port. |
| `ModelContextProtocol.StopServer` | Stop the server before a clean restart. |
| `ModelContextProtocol.RefreshTools` | Re-register toolsets after enabling a plugin. |
| `ModelContextProtocol.GenerateClientConfig Codex` | Generate Codex project configuration. |
| `ModelContextProtocol.GenerateClientConfig All` | Generate every supported client configuration. |

## Keep the effective endpoint consistent

Treat these as three independent facts that must agree:

1. the Codex MCP URL in `.mcp.json` or `.codex/config.toml`;
2. the port and path in Unreal settings, including any port override recorded for this launch;
3. the address and port of the live listener owned by the Unreal Editor process.

Do not infer the live port from configuration alone. Verify the Unreal Output Log and the operating-system listener before reporting recovery.

UE 5.9 uses the configured port and URL path when `ModelContextProtocol.StartServer` runs without arguments. Older builds can use the compiled default port. Never use it to restart a working custom-port server. A message such as “already running on port 8100, stopping first” followed by “starting on port 8000” indicates a failed recovery.

## Recover a custom-port connection

1. Read the effective Codex URL and Unreal settings before changing anything.
2. Inspect the listener owner. If the configured port is already owned by the target Unreal Editor, leave the server running.
3. Save the affected level and assets before any Editor restart.
4. If the server is down, run `ModelContextProtocol.StartServer <port>` only when the installed build demonstrably honors the argument. Stop if the Output Log reports another port; do not issue repeated start commands.
5. When console restart is unreliable, close the Editor cleanly and relaunch the project with:

   ```text
   UnrealEditor <Project>.uproject -ModelContextProtocolStartServer -ModelContextProtocolPort=<port>
   ```

6. Require all of the following before resuming mutations:
   - the launch arguments, settings or verified Engine defaults select the intended port;
   - the Unreal Output Log reports that exact port;
   - the operating system shows a listener on that port owned by Unreal Editor;
   - a newly initialized Codex task can call `list_toolsets`.

MCP tool inventory and connection state can be fixed at task initialization. Restoring the listener does not prove that the current task reconnected. Start a new task when the host still exposes no Unreal MCP meta-tools after server recovery.

## Run the deterministic preflight

Use this script for direct HTTP connections. It does not inspect a STDIO proxy's session or cached tool catalog; use the proxy recovery checks below for that transport.

From the `unreal-mcp` skill directory, run:

```text
python scripts/check_endpoint.py --project-root <project-root>
```

For automatic discovery, the script checks the project's `.codex/config.toml`,
then its `.mcp.json`, then the bundled `.mcp.json`. It uses the first file
that configures the Unreal connection. An active proxy or a disabled direct
entry cannot supply a direct URL. To check known active files explicitly, pass
`--client-config <path>` for each. Their direct URLs must agree. For a
renamed direct Unreal server, pass its exact name with `--server-name <name>`.
The URL selected from disk still requires a read-only check through the session.

The script compares the selected Codex HTTP URL, the per-user Unreal MCP
settings, the latest project log, the active TCP listener, and its owning
process. A `-ModelContextProtocolPort=<port>` recorded on the latest launch's
command line takes precedence over the saved port. The preflight still checks
the startup and listener messages for that port. It prefers the UE 5.9 user section over the legacy section and checks the logged URL path when present. Without a user section, a path-bearing startup message allows checking the stock `8000/mcp` defaults or an explicit launch port. A custom path still requires matching settings. Treat a nonzero exit or `runtime_endpoint_verdict: FAIL` as a hard
stop. Do not restart the server merely because the preflight failed; resolve
the reported mismatch by evidence.

A runtime `PASS` deliberately returns `mutation_gate:
PENDING_LIST_TOOLSETS`. Clear that gate only from a newly initialized Codex
task by calling `list_toolsets` and one read-only Unreal query. The script does
not claim that the current task acquired MCP tools.

## Tool-search mode

UE 5.9 enables tool search by default. For a read-only PIE check, first call `list_toolsets` and use the returned names. If the following names are present, send each request separately in order. These lines show the meta-tool followed by its input.

```text
describe_toolsets {"toolset_names":["EditorToolset.EditorAppToolset"]}
describe_tools {"tool_names":["EditorToolset.EditorAppToolset.IsPIERunning"]}
call_tool {"toolset_name":"EditorToolset.EditorAppToolset","tool_name":"IsPIERunning","arguments":{}}
```

Inspect `toolsets` or `tools` and per-name `errors` after each description. Use `include_schemas: true` on `describe_toolsets` only when the whole set is needed. Check `annotations.accessMode`, `readOnlyHint`, the operation description and its arguments before choosing a read-only check. A valid boolean `returnValue: false` here means PIE is inactive. An Editor-only query rejected during PIE does not establish a connection failure.

On older servers with `describe_toolset`, use the advertised singular arguments and schemas. If `bEnableToolSearch=False`, the client may see direct schemas. For this plugin's mutation workflow, restore tool search with permission and repeat the normal gate if `list_toolsets` is unavailable.

UE 5.9 can stream `tools/call` progress when a client accepts `text/event-stream` and sends a progress token. Wait for the matching final JSON-RPC result or error. Check MCP `isError` and domain failures. If disconnected, inspect state before retrying to prevent duplicate edits.

### Finding UE 5.9 capabilities

Discover by task. Check which plugins are active before assuming a tool is missing. Search for World Partition and Data Layers for streaming, NavMesh for navigation, Widget Finder and Input for UI diagnosis, and Perf for CPU or GPU data. Unreal Insights has a separate MCP server. Keep live trace control, repository writes, Fab downloads, license acceptance and billable generation within explicit task authorization. See Epic's [UE 5.9 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes) and [Unreal MCP reference](https://dev.epicgames.com/documentation/unreal-engine/unreal-mcp-in-unreal-editor).

## Proxy recovery

With the optional proxy, Codex connects to `unreal-mcp-proxy` over STDIO while the proxy reconnects to Unreal. Keep that configured connection during normal Editor recovery rather than adding a second direct HTTP connection.

- `unreal_mcp_status` reports whether the proxy holds an initialized upstream session. It does not test current reachability.
- Visible tools may come from a cached catalog. Require a successful `list_toolsets` call and a read-only Unreal query before resuming mutations.
- With no cached catalog and no upstream session, only `unreal_mcp_status` is exposed. After recovery the proxy sends `notifications/tools/list_changed`; the client must fetch `tools/list` again.
- If the host keeps a status-only or stale catalog, use its reconnect or configuration-reload action if available. Otherwise start a new Codex task; restart the client if its MCP session is still stale. Client refresh is separate from the proxy's normal reconnection to Unreal.
- Stopping an active proxy closes Codex's STDIO connection. `Transport closed` requires client reconnection; starting an unrelated proxy process does not repair it. Obtain authorization before stopping a proxy used by another active task.
- Inspect the recorded upstream endpoint, the target Editor's MCP startup log and listener owner, and proxy stderr when calls fail. Multiple running Editors do not establish which one the proxy targets. Follow the installed Engine's `Extras/Proxy/README.md` for its transport limits.

## Identify the editor

When several Editors are running, confirm which one answers before making changes.

- Recent Engine builds include instance metadata in the `initialize` result and in `server/discover` on protocol `2026-07-28`, under `_meta["com.epicgames.unrealengine/instance"]`: `processId`, `engineVersion`, `engineBranch`, `engineChangelist`, `projectName`, `engineDirectory`, `projectDirectory`, and `projectFile`. Probe the configured endpoint and compare `projectDirectory` or `projectFile` with the workspace you expect.
- A separate endpoint probe can reach the expected Editor while a Codex session still uses older settings. Confirm the workspace in a read-only query through the current session. If an in-Editor Python execution tool is available, run `import os; print(os.getpid())` through that connection and compare the result with the verified Editor PID.
- Without instance metadata, find the process that owns the configured port. Editors can share one executable path. Check the process's project argument or query the project directory through the session. For a proxy, also inspect its recorded upstream endpoint. If the session's target remains ambiguous, resolve it before making changes.

## Concurrent calls

MCP accepts concurrent requests and handles dispatch synchronization. Asynchronous operations can overlap, so submission order is not an execution or completion guarantee. Serialize dependent work and mutations affecting the same asset or Editor state. Keep game-thread MCP calls sequential under the project policy. Parallel work requires independent operations, explicit tool support for safe overlap, and permission from applicable project instructions. Coordinate ownership when multiple agents share one Editor.

## Recovery matrix

| Symptom | Recovery |
|---|---|
| Unreal tools are absent or `list_toolsets` fails | Check both direct and proxy configuration. Resolve the recorded endpoint and target Editor listener; follow Proxy recovery for a proxy connection. Use `ModelContextProtocol.StartServer` only for the compiled default port; follow custom-port recovery otherwise. |
| Configured port already in use | Identify the owning process. If it is the target Unreal Editor, keep the port. If another process owns it, choose one new port, update both sides, and restart cleanly. |
| Several Editors may be running | Give each workspace a fixed, unique port and use **Identify the editor** to compare the returned project or process identity before mutations. |
| Output Log switches from a custom port to the default | Treat recovery as failed. Save, close cleanly, and relaunch with explicit `-ModelContextProtocolStartServer -ModelContextProtocolPort=<port>` arguments. |
| Listener is healthy but tools remain absent | Start a new Codex task so the MCP client and tool inventory initialize again. |
| Expected toolset missing | Check plugin enablement and registration. After authorized changes run `ModelContextProtocol.RefreshTools`, reconnect as needed and recheck the schema. |
| Calls hang or fail | Wait for compilation or level loading. Check PIE state and defer Editor-only calls during active play. Preserve user-owned sessions. |
| Docked context is empty | Dock the Codex surface inside a supported asset editor before querying docked context. |
| Concurrent calls produce conflicting results | Serialize dependent calls and mutations affecting the same state. Keep game-thread calls sequential; permit independent overlap only when tool support and project instructions allow it. |
