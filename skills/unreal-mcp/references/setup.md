# First-time Unreal MCP setup

Use this reference for first-time MCP configuration or optional proxy installation. Steps 1-3 configure direct HTTP access. The optional proxy keeps the client session open while Unreal is unavailable; live tools still require the Editor.

## 1. Enable Unreal plugins

UE 5.9 enables Unreal MCP by default. Check **Edit > Plugins** for Unreal MCP and All Toolsets or the specific toolset plugins needed. Confirm the target `.uproject` and existing settings before changing anything. Where explicit plugin entries are needed, merge only the required entries into the existing `Plugins` array. For example:

```json
[
  {"Name": "ModelContextProtocol", "Enabled": true},
  {"Name": "AllToolsets", "Enabled": true}
]
```

`ModelContextProtocol` supplies the server and transport. `AllToolsets` supplies the tools. Enable selected toolset plugins instead of `AllToolsets` when a smaller surface is required.

## 2. Start the server

In a standard UE 5.9 interactive Editor, auto-start defaults to on. Check **Editor Preferences > Agentic Workflows > Model Context Protocol**, the Output Log and listener first. Leave a working server running. Commandlets require explicit `-ModelContextProtocolStartServer` to opt in.

Only if the server is down and using the default endpoint, start it from the Unreal console:

```text
ModelContextProtocol.StartServer
```

Use the no-argument command only for the compiled default endpoint. For a custom port, read [operations.md](operations.md) before restarting an existing server. Do not assume that a saved `ServerPortNumber` changes the no-argument console command in every installed build.

If an authorized override is necessary, check the per-user settings file:

```text
<Project>/Saved/Config/<Platform>Editor/EditorPerProjectUserSettings.ini
```

```ini
[/Script/ModelContextProtocol.ModelContextProtocolSettings]
bAutoStartServer=True
bEnableToolSearch=True
ServerPortNumber=8000
ServerUrlPath=/mcp
```

This is the UE 5.9 section. Older builds can use `[/Script/ModelContextProtocolEngine.ModelContextProtocolSettings]`. Use the section owned by the running build. Avoid duplicate sections and preserve existing custom values. A missing user override can mean the Editor inherited its defaults.

This plugin bundles Unreal's default port `8000`. Use another port when required by the local environment, and keep the Unreal setting and the effective Codex MCP URL matched.

For reliable custom-port startup, launch the Editor with:

```text
UnrealEditor <Project>.uproject -ModelContextProtocolStartServer -ModelContextProtocolPort=<port>
```

After startup, verify the exact port in the Unreal Output Log and on the operating-system listener. Configuration files alone are not runtime evidence.

## 3. Configure Codex

For standalone Codex, this plugin bundles the default endpoint in `.mcp.json`. In UE 5.9 the Unreal Assistant panel can also connect its own agent to the current Editor via ACP without generating client files. Keep these sessions separate. The MCP Client Toolset's local stdio option launches external servers from Unreal and does not configure Codex's incoming connection to the Editor.

When configuring a standalone project without the plugin, run:

```text
ModelContextProtocol.GenerateClientConfig Codex
```

The command writes project-scoped `.codex/config.toml` for Codex. It refuses to overwrite an existing file; merge the server entry manually in that case.

A minimal manual entry is:

```toml
[mcp_servers.unreal-mcp]
url = "http://127.0.0.1:8000/mcp"
```

For a custom endpoint, set the project entry above to the Editor's URL. When the plugin also supplies an active direct server, disable the bundled entry using the plugin-specific `enabled = false` setting in step 4. Verify that the current session uses the project entry before editing.

## 4. Optional: configure the Engine proxy for Codex

Check for the platform executable under `Engine/Plugins/Experimental/ModelContextProtocol/Extras/Proxy` in the installed Engine. Some installations contain only third-party notices in that directory. Keep direct HTTP access if the binary is absent. This plugin does not distribute the executable.

Choose the binary for the operating system running the MCP client:

| Platform | Binary under `Extras/Proxy` |
|---|---|
| Windows x64 | `Bin/Win64/unreal_mcp_proxy.exe` |
| macOS arm64 | `Bin/Mac/unreal_mcp_proxy` |
| Linux x64 | `Bin/Linux/unreal_mcp_proxy` |
| Linux arm64 | `Bin/LinuxArm64/unreal_mcp_proxy` |

The Engine installer operates on an MCP JSON file, not Codex's TOML configuration. Prepare a project-owned `.mcp.json` with a direct `unreal-mcp` HTTP entry matching the actual Editor endpoint. Do not run the installer against the bundled plugin file or overwrite existing project configuration. From `Extras/Proxy`, run the matching binary with the actual JSON path:

```powershell
.\Bin\Win64\unreal_mcp_proxy.exe --mcp-json "C:\path\to\project\.mcp.json" install
```

On macOS use `./Bin/Mac/unreal_mcp_proxy`; on Linux use `./Bin/Linux/unreal_mcp_proxy` or `./Bin/LinuxArm64/unreal_mcp_proxy` with the same arguments.

The installer replaces the HTTP entry with a STDIO `unreal-mcp-proxy` entry and retains the original under `_upstreamEntry`. Preserve that metadata in the JSON file. For Codex, copy the generated entry's exact `command` and `args` into `[mcp_servers.unreal-mcp-proxy]` in the project's `.codex/config.toml`. Do not guess executable arguments or insert the install subcommand into the runtime entry. Copy `cwd` only when generated or required by the Engine README. `_upstreamEntry` is installer metadata, not a Codex TOML server field.

Disable the direct connection before enabling the proxy. For a plugin-bundled server, use the installed plugin identifier in the project configuration; for example, the personal installation uses:

```toml
[plugins."unreal-editor-skills-for-codex@personal".mcp_servers.unreal-mcp]
enabled = false
```

Use `@fairypark` when that is the installed marketplace. Disable any separate `[mcp_servers.unreal-mcp]` entry with `enabled = false` as well. Keep exactly one active Unreal connection. See the [official Codex MCP configuration](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) and [configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference).

Reload the client configuration once after installation and start a new Codex task. Later Editor shutdowns normally do not require stopping the proxy. If an Editor integration rewrites the proxy JSON, turn off that integration's automatic client-configuration writes after authorization.

To restore direct access, run the same Engine command with `uninstall`, restore the direct Codex URL from `_upstreamEntry`, remove or disable the proxy entry, and re-enable the direct server. Reload the client configuration afterward.

The proxy's cached catalog is scoped to the configuration path, proxy path, Engine build identity, and client protocol version. A cached catalog or connected proxy does not prove live access. Follow [operations.md](operations.md#proxy-recovery) and the installed Engine's `Extras/Proxy/README.md` for cache behavior and transport limits.

## 5. Run several editors at once

Each Unreal Editor serves MCP on `ServerPortNumber`, `8000` by default. A second Editor on the same machine cannot bind the same port, and a client configured for that port can silently reach the first Editor. Give each project or engine workspace a fixed port:

1. Choose one stable port per workspace (for example, `8100`, `8101`, ...). Do not rely on an Editor selecting a free port; a client continues to talk to whatever process owns its configured port.
2. Set `ServerPortNumber` in that project's `EditorPerProjectUserSettings.ini` (step 2), or launch with `-ModelContextProtocolPort=<port>`. The direct HTTP preflight can verify an override recorded in the project's startup log.
3. Point the workspace's Codex entry in `.codex/config.toml` at the same `http://127.0.0.1:<port>/mcp` URL. If using the Engine proxy, use a project-owned `.mcp.json` with that same endpoint as the proxy installer input (step 4), then copy the generated STDIO entry into that workspace's Codex TOML.
4. Start each Codex task from its own workspace so it loads the intended project-scoped configuration. Keep exactly one active direct or proxy Unreal connection for that workspace.

Before mutations, identify which Editor answered by following [Identify the editor](operations.md#identify-the-editor) in `operations.md`.

## Verify

- Confirm the Unreal Output Log shows server startup.
- Confirm the reported port matches the configured Codex URL and is owned by the Unreal Editor process.
- Confirm Codex lists the configured `unreal-mcp` or `unreal-mcp-proxy` connection. For a proxy, connection status alone does not establish Editor reachability.
- Call `list_toolsets`.
- Test a read-only request such as checking PIE state using the [tool-search example](operations.md#tool-search-mode).
