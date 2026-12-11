# Unreal Editor Skills for Codex

Community-maintained Codex workflows for controlling and extending a live Unreal Editor through MCP.

This project adapts Epic Games' MIT-licensed `unreal-engine-skills-for-claude-code-plugin` for Codex. It contains Codex skills, MCP wiring, and a Windows-native project-context hook. It does not bundle Unreal Engine code, `ModelContextProtocol`, or `AllToolsets`.

## Install

Add the Fairypark marketplace, then install the execution plugin and its optional reasoning companion:

```powershell
codex plugin marketplace add fairypark/unreal-editor-skills-for-codex
codex plugin add unreal-editor-skills-for-codex@fairypark
codex plugin add unreal-development-handbook-for-codex@fairypark
```

`unreal-editor-skills-for-codex` works independently. Installing
`unreal-development-handbook-for-codex` adds design-first and validation-first reasoning
before non-trivial Editor execution; the Editor plugin falls back to a compact task contract
when the Handbook is absent.

Fully quit and restart the Codex or ChatGPT desktop app after installation. Start a new Codex task in the Unreal project so the installed skills, MCP connection, and session hook are loaded.

To update an existing installation:

```powershell
codex plugin marketplace upgrade fairypark
codex plugin add unreal-editor-skills-for-codex@fairypark
codex plugin add unreal-development-handbook-for-codex@fairypark
```

## Included skills

- `unreal-mcp`: inspect and mutate a live Unreal Editor safely.
- `building-grounding`: place or repair building Actors on sloped terrain by
  validating all four load-bearing base corners, with a foundation fallback for
  non-planar ground. `environment-level-design` routes architecture placement
  through this Skill automatically; it can also be invoked explicitly.
- `create-toolset`: author AI-callable Unreal C++ or Python toolsets.
- `unreal-skill`: create project- or plugin-specific Unreal Agent Skills.
- `environment-level-design`: execute an approved level brief through live Landscape, PCG,
  Foliage, materials, lighting, collision, save, PIE, and evidence operations. It uses the
  Handbook's `design-unreal-worlds-and-levels` and `validate-unreal-production` skills when
  installed, but keeps a minimal fallback contract so the execution plugin remains independent.
  When `UnrealToolsetsExtension` is available, persistent `CameraActor` evidence can be written
  as a verified PNG plus receipt and revalidated immediately before review handoff.
- `unreal-usage-metrics`: manage optional local-only usefulness metrics.

## Optional local usage metrics

The plugin can collect small operational signals to help evaluate whether its Unreal
workflows are reliable and useful. Collection is off until the user explicitly opts in.
The first-use question appears only in an Unreal project and does not delay the current task.

Metrics remain on the user's device. The plugin never stores prompts, assistant messages,
paths, project names, Actor or Asset names, tool arguments, tool response contents, or raw
session identifiers. Events are retained for up to 90 days and can be summarized or deleted
at any time.

Ask Codex naturally:

- `Enable Unreal plugin usage metrics.`
- `Disable Unreal plugin usage metrics.`
- `Show my Unreal plugin usage metrics summary.`
- `Show my UnrealToolsetsExtension usefulness summary.`
- `Show a shareable UnrealToolsetsExtension usefulness summary.`
- `Rate UnrealToolsetsExtension usefulness 5 out of 5.`
- `Delete the stored Unreal plugin usage metrics.`

Disabling stops new collection but preserves existing events. Deletion is a separate explicit
action. See [`docs/USAGE_METRICS.md`](docs/USAGE_METRICS.md) for the complete privacy and
maintenance contract.

## Prerequisites

1. An Unreal Engine build with Unreal MCP (`ModelContextProtocol`) and the required toolset plugins. Enable All Toolsets for the default collection or select individual plugins.
2. A running Editor with tool search enabled. UE 5.9 normally starts the server automatically in interactive sessions. Check the listener before starting anything manually. See [setup](skills/unreal-mcp/references/setup.md).

The bundled MCP connection uses Unreal's default endpoint, `http://127.0.0.1:8000/mcp`.

If the local environment requires a custom endpoint, configure it as a project-scoped override and keep the Unreal server endpoint and the effective Codex MCP URL in sync.

If you run multiple Editors, assign a fixed port to each workspace and confirm the responding project and process in the current Codex session before editing. See [multi-Editor setup](skills/unreal-mcp/references/setup.md#5-run-several-editors-at-once) and [Editor identification](skills/unreal-mcp/references/operations.md#identify-the-editor).

### Optional proxy for Editor recovery

Engine builds shipping the `unreal_mcp_proxy` executable under `Engine/Plugins/Experimental/ModelContextProtocol/Extras/Proxy` can keep Codex's MCP session open while the Editor is unavailable and reconnect when it returns. Check for the platform binary before switching transports. Verify recovery with a read-only Unreal query because the proxy can serve cached tool definitions.

See [proxy setup for Codex](skills/unreal-mcp/references/setup.md#4-optional-configure-the-engine-proxy-for-codex) for the Engine installer and Codex TOML adaptation, and [proxy recovery](skills/unreal-mcp/references/operations.md#proxy-recovery) for status, stale catalogs, and reconnection. The bundled default remains direct HTTP; keep one active Unreal connection when opting into the proxy.

## Verify

1. Start Unreal Editor and its MCP server.
2. Start a new Codex task in the Unreal project.
3. Ask Codex to check whether PIE is running without changing the Editor.
4. Confirm that Codex discovers the Unreal toolsets and returns live Editor state. See the [read-only example](skills/unreal-mcp/references/operations.md#tool-search-mode).

### Unreal Engine 5.9

Unreal MCP remains experimental. The default discovery flow uses `list_toolsets`, `describe_toolsets`, `describe_tools` and `call_tool`. Older servers advertising singular `describe_toolset` retain their own workflow. UE 5.9 also supports [Markdown Agent Skills](skills/unreal-skill/SKILL.md#markdown-skill-in-ue-59) and [explicit tool access modes](skills/create-toolset/SKILL.md#enforce-shared-contracts).

Read-only checks on UE 5.9.0 covered the Windows endpoint preflight, all four meta-tools, PIE state, filtered actor lookup and Markdown skill retrieval. Earlier UE 5.8 checks covered the legacy discovery flow and current-level lookup. See [v0.4.8](docs/releases/v0.4.8.md) for scope and limitations.

For environment work, ask Codex to implement or improve a level. With the Handbook installed,
the first level-work Skill activation explicitly announces that the applicable Handbook Skills
and chapters are mandatory, then Codex establishes the design and validation contract before
using the execution skill. The execution skill keeps the builder responsible for mutations and
follows the current host or
project policy for any separate read-only reviewer. A self-review is explicitly labeled
non-independent and cannot approve blockout promotion; that gate remains pending until
a separate reviewer can evaluate the declared references and runtime evidence. Evidence
promotion requires a persistent camera, a unique local PNG, its paired `.evidence.json`
receipt, and successful handoff-time verification rather than the existence of a screenshot
filename alone.

## Environment reuse and targeted diagnosis

The environment skill includes [vegetation source and substrate checks](skills/environment-level-design/references/vegetation-and-ground-cover.md), [versioned source-collection operations](skills/environment-level-design/references/production-asset-operations.md), and a [conditional capture fallback](skills/environment-level-design/references/capture-fallback.md). Read the paired [Korean review](skills/environment-level-design/references/environment-reuse-review.ko.md) for the same decision boundaries. The five installable JSON templates include a coupled meadow system and a source-check record. The scalar sample comparator validates only recorded field samples; it does not certify GPU provenance or visual quality.

These are Codex-specific extensions. No project meshes, textures, UAssets, or marketplace content are bundled, and previous visual approval does not transfer to another scene.

For blockout production, the approved floor plan governs placement and post-batch checks.
Independent reference-fidelity review precedes production conversion. Replace or retire
visible blockout primitives within the declared representative-slice scope before accepting
that slice, then repeat the checks as production coverage expands. Preserve the project's
partition mode and intentional lighting; new blank-level observation lighting follows the
approved design contract. The same workflow has a standalone contract when the Handbook
is unavailable.

## Repository validation

Pull requests and pushes to `main` run Windows regression tests and the official Plugin
and Skill validators. See [validation instructions](docs/VALIDATION.md) for dependencies,
the pinned validator source, local commands, and the distinction between package checks
and live Unreal evidence.

## Safety

MCP tools can modify live `UObject` state, assets, levels, and project files. Save and create a source-control recovery point before bulk operations. Keep game-thread MCP calls sequential and serialize dependent calls and mutations affecting the same state. MCP can synchronize concurrent requests, but independent overlap requires explicit tool support and permission from project policy; request order does not guarantee completion order. Verify every result and treat programmatic in-editor Python execution as privileged.

## Attribution

See `LICENSE` and `THIRD_PARTY_NOTICES.md`. This project is not affiliated with or endorsed by Epic Games, OpenAI, or Anthropic.

Reusable English and Korean introduction copy is available in
[`docs/PLUGIN_DESCRIPTION.md`](docs/PLUGIN_DESCRIPTION.md).
