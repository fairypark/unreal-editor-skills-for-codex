# Python ToolsetRegistry toolsets

## Structure

- Decorate the class with `@unreal.uclass()` and inherit from `unreal.ToolsetDefinition`.
- Keep one toolset class per file.
- Put `@toolset_registry.tool_call` immediately above `@staticmethod`. On UE 5.9 pass the appropriate `mode` explicitly (`READ`, `WRITE` or `EXECUTE`). Check the installed decorator signature on older builds.
- Type-annotate every parameter and return value with standard Python annotations.
- Keep private helpers static, underscore-prefixed, and at the end of the class.

```python
@unreal.uclass()
class MyToolset(unreal.ToolsetDefinition):
    """Manages MyThings in the current level."""

    @toolset_registry.tool_call(mode=unreal.ToolAccessMode.READ)
    @staticmethod
    def find_things(name_pattern: str) -> list[MyThing]:
        """Returns matching things.

        Args:
            name_pattern: Substring matched against thing names.

        Returns:
            Matching things, or an empty list when none match.
        """
        if not name_pattern:
            raise ValueError("name_pattern must not be empty.")
        ...
```

## Registration

Registration is not automatic. Add the class to the plugin's existing registration flow and call:

```python
unreal.ToolsetRegistry.register_toolset_class(MyToolset)
```

Unregister it during plugin shutdown. Follow the neighboring package's `__init__.py` or `init_unreal.py` pattern.

## Reloading

Reload the changed Python package using the project's existing registration and reload flow. Then run `ModelContextProtocol.RefreshTools` and rediscover the live schema. Reconnect if it is stale. If the project already authorizes Python Remote Execution and the installed Engine includes the helper, the remote reload command is:

```text
python Engine/Plugins/Experimental/ToolsetRegistry/Content/Python/toolset_registry/tests/reload_remote.py <plugin>
```

Keep remote execution disabled unless explicitly authorized. Rediscover tests after the reload.
