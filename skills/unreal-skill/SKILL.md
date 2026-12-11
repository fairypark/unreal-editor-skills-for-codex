---
name: unreal-skill
description: Create, update, or review an Unreal Engine Agent Skill registered inside a live Unreal project, distinct from Codex SKILL.md files. Trigger for UAgentSkill, AgentSkillToolset CreateSkill/ListSkills/GetSkills/UpdateSkill, Python @agent_skill classes, skill UAssets, or project/plugin Skills folders. Do not trigger when authoring a Codex skill, creating an MCP toolset, or merely invoking an existing Unreal Agent Skill.
---

# Author an Unreal Agent Skill

Package durable project knowledge that an agent cannot infer from tool schemas, such as naming rules, folder layout, setup constraints, and canonical multi-step workflows.

## Apply design principles

- Include novel project knowledge, not facts discoverable through tools.
- Brief a knowledgeable Unreal colleague instead of writing introductory documentation.
- Keep instructions flexible enough to survive routine project changes.
- Avoid fixed tool names, orchestration details, model names, and other fragile host-specific references.
- Spend as little context as possible.

## Choose the implementation path

1. Follow `$unreal-mcp` discovery. Find the Agent Skill tools (UE 5.9 example `ToolsetRegistry.AgentSkillToolset`). Call `ListSkills` and inspect relevant existing skills with `GetSkills` using their exact returned keys.
2. Reuse or update an existing skill when it already covers the workflow.
3. Choose:
   - a Markdown folder for source-controlled instructions in a UE 5.9 project or enabled Unreal plugin
   - a Python `UAgentSkill` subclass when the skill belongs to a version-controlled code plugin
   - a Content Browser UAsset when the skill is project-specific and does not belong in a plugin.

## Write the two fields

- **Description:** one or two sentences explaining what the skill covers and when it applies.
- **Instructions:** the essential guidance loaded when the skill activates.

Assume the runtime agent discovers tools dynamically. Describe workflow and constraints rather than a fixed tool inventory.

## Markdown skill in UE 5.9

Use `<Project>/Skills/<name>/SKILL.md` or `<Plugin>/Skills/<name>/SKILL.md` in an enabled Unreal plugin. Keep the folder name stable. The registry key follows the folder path, for example `/Skills/Project/review-imports`. Engine-provided skills can also appear in the list. Leave Engine files untouched. Codex plugin installation and Unreal project discovery are separate.

```markdown
---
name: review-imports
description: Check the project's staging rules before promoting an imported prop.
---
Inspect dependencies and collision in the staging folder. Record the review
in [the import checklist](checklist.md) before moving the asset.
```

Keep any linked files alongside the instructions and verify relative links resolve. Edit Markdown at its source. Reserve `CreateSkill` and `UpdateSkill` for UAssets.

## Python skill

```python
import unreal
from toolset_registry.agent_skill import agent_skill

_INSTRUCTIONS = (
    "Apply the project's canonical setup before creating this asset.\n"
    "Verify the result against the project naming and folder rules.\n"
)

@agent_skill
class MySkill(unreal.AgentSkill):
    """Provides project-specific guidance for the X workflow."""

    instructions = _INSTRUCTIONS
```

Place skill files in the plugin package's existing `skills/` area, import them from its `__init__.py`, and ensure `init_unreal.py` imports the package. Skills register on import. Reload the Python package before verification.

## UAsset skill

Use `AgentSkillToolset` through `$unreal-mcp`:

- Follow the live input casing. On UE 5.9, `CreateSkill` takes `folderPath`, a PascalCase `assetName`, `description` and `details` with the instructions.
- For `UpdateSkill`, provide the full `skillPath`, revised `description` and `details`.

## Verify

Repeat `ListSkills` to confirm the expected key and description. Pass the key in `skillPaths` to `GetSkills` on UE 5.9 and verify that the response includes that key and the intended instructions. Report missing entries or stale content before handing off.
