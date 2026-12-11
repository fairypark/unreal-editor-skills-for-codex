---
name: unreal-mcp
description: Use a live Unreal Editor through the unreal-mcp server. Trigger for inspecting or changing levels, actors, Blueprints, widgets, materials, Niagara, Control Rigs, Sequencer, behavior/state trees, GAS, meshes, assets, Editor selection, automation tests, or Live Coding. Also trigger on .uproject files, UE macros and types, Content Browser, Outliner, PlayerStart, and asset prefixes such as BP_, WBP_, M_, MI_, NS_, CR_, SK_, SM_, and ABP_. Do not trigger for conceptual Unreal documentation questions or unrelated uses of words such as blueprint, widget, or sequencer.
---

# Unreal MCP

Use the live Editor instead of giving the user manual UI instructions whenever an exposed tool can complete the task.

## Route first-time level work through the Handbook gate

For a task that creates, rebuilds, dresses, or materially changes a level, world, or environment, do not use this low-level Skill as the first execution path. Activate `environment-level-design` first. If `design-unreal-worlds-and-levels` is discoverable, its first level-work activation must announce that the Unreal Development Handbook for Codex is mandatory and must follow every applicable Handbook Skill and chapter before any Editor mutation. Only narrow, isolated operations may start here directly.

## Discover and dispatch

Inspect the current connection's tools. Codex may prefix names. With UE 5.9 tool search enabled:

1. Call `list_toolsets` and keep the exact names, including module or Python package prefixes.
2. Pass a narrow `toolset_names` array to `describe_toolsets`. Its default summaries omit schemas.
3. Pass the returned full names in `tool_names` to `describe_tools`, or request `include_schemas: true` in step 2. Check each requested entry and the `errors` map even on transport success. Stop on missing or failed lookups.
4. Check the schema, access mode and actual effects. Dispatch via `call_tool` with the exact `toolset_name`, operation `tool_name` and schema-matching `arguments`. For a top-level tool omit `toolset_name`. See the [read-only example and older servers](references/operations.md#tool-search-mode).
5. Wait for the final result. Progress, a partial response or a timeout cannot establish success. Check the operation's status and verify state before continuing or retrying a change.

If only singular `describe_toolset` is advertised, follow that legacy schema and inspect its returned tools before dispatch. When tool search is disabled, inspect the directly exposed schemas. Keep the mutation checks below in force.

The connection may appear as `unreal-mcp-proxy` when the Engine's optional proxy is installed. It retains Unreal's native discovery and dispatch tools; use the configured connection rather than adding a duplicate direct HTTP server.

Missing tools do not prove that the Editor is stopped. Check the configured direct or proxy connection and follow [references/operations.md](references/operations.md). A proxy can remain connected while Unreal is unavailable, and a client can retain a stale catalog after recovery. `unreal_mcp_status` reports the proxy's initialized upstream session state, not current reachability. Verify recovery with `list_toolsets` and a read-only Unreal query before mutations. Read [references/setup.md](references/setup.md) for first-time configuration or optional proxy installation.

Before restarting an existing MCP server or working with a non-default endpoint, read [references/operations.md](references/operations.md). Resolve the configured Codex URL, the Unreal port setting, and the active listener as separate facts. Do not run the no-argument `ModelContextProtocol.StartServer` command against a custom-port project.

When more than one Unreal Editor may be running, follow [Identify the editor](references/operations.md#identify-the-editor) and verify the target workspace through the current session before any mutation.

Before the first mutation in a newly initialized task, run
`scripts/check_endpoint.py --project-root <project-root>` when the project uses
a direct HTTP MCP endpoint. Continue only when it reports `runtime_endpoint_verdict:
PASS`, then call `list_toolsets` and one read-only Unreal query to clear its
`PENDING_LIST_TOOLSETS` mutation gate.

For a STDIO proxy, the HTTP preflight script does not establish proxy readiness. Resolve its recorded upstream endpoint, verify the target Editor listener, and follow the proxy recovery checks in `references/operations.md` before mutations.

## Apply hard safety constraints

- Save the affected level and assets before bulk changes and again after success.
- Create a source-control checkpoint before multi-asset or difficult-to-undo operations.
- MCP accepts concurrent requests and synchronizes dispatch; asynchronous tools can overlap, and request order does not guarantee execution or completion order. Serialize dependent calls and mutations affecting the same asset or Editor state. Keep game-thread MCP calls sequential under this project's policy. Use parallel calls only for independent work when the tools explicitly support safe overlap and applicable project instructions permit it. Multiple agents sharing an Editor must coordinate conflicting changes.
- Wait for C++ and shader compilation to finish. Use the discovered `CompileLiveCoding` tool for supported function-body changes. New reflected functions need a full build and Editor restart. Preserve work and obtain authorization before interrupting the session.
- Check Blueprint, widget, material, and asset operation statuses even when no transport exception occurred.
- Check PIE state before Editor-only operations. Leave existing play sessions running and defer incompatible operations until play ends or the user authorizes stopping it.
- Treat programmatic in-editor Python execution as privileged arbitrary code.

## Route isolated building placement through grounding

For a narrow operation that places, moves, rotates, duplicates, or otherwise
adjusts a building, structure, foundation, slab, wall kit, or architecture
asset against terrain, activate `$building-grounding` before the mutation. It
must validate all four load-bearing base corners, even when the user has not
reported floating geometry. A low-level transform or spawn success does not
replace that grounding gate. For broader level work, route through
`environment-level-design` first and let it invoke the same downstream Skill.

## Verify marketplace asset imports

When another workflow downloads or adds Fab or other marketplace content:

- Determine the target project's current engine version from the live Editor or
  `.uproject` file. Prefer that exact version; if it is unavailable, accept only
  the newest version the marketplace explicitly shows as supported.
- Never guess support for an unlisted engine version. Report the project version
  and selected fallback version whenever they differ.
- Keep the current level loaded and do not place imported assets, save the level,
  trigger PIE, or restart the Editor unless the user separately requests it.
- Verify that the expected content folder exists and that representative assets
  are recognized by the Asset Registry or Content Browser.
- Inspect relevant recent log messages for import, load, serialization, or engine
  version warnings before reporting success.

## Load project-specific Unreal skills

For unfamiliar project work, discover the live Agent Skill toolset (for example, `ToolsetRegistry.AgentSkillToolset` on UE 5.9):

1. Invoke `ListSkills` through `call_tool`.
2. Pass the exact returned keys to `GetSkills`, including any Markdown skills under `/Skills/`. Verify each requested key has instructions.
3. Follow relevant project instructions before generic defaults.

Unreal and Codex discover skills separately even when both use `SKILL.md`. Check the source and scope of project instructions before applying them.

## References

- Read [references/setup.md](references/setup.md) for first-time server setup, Codex configuration, and optional proxy installation.
- Read [references/operations.md](references/operations.md) for console commands, proxy recovery, and connection failures.

Use `$create-toolset` when adding AI-callable Unreal tools. Use `$unreal-skill` when authoring an in-editor Unreal Agent Skill.
