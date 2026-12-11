# Toolset testing and final review

## Live Editor loop

1. Discover the current tool names and input schemas. Use `CompileLiveCoding` for supported C++ function-body changes. For a new `UFUNCTION`, save work and arrange an authorized full build and Editor restart. For reloaded Python tools, run `ModelContextProtocol.RefreshTools`. Reconnect if needed and inspect the returned schema, including `annotations.accessMode` and `readOnlyHint`.
2. Invoke the discovered `DiscoverTests` before other automation-test tools.
3. Filter with `ListTests` to confirm discovery.
4. Run full test paths with `RunTests`.
5. Poll `GetTestStatus`.
6. Read detailed failures and warnings with `GetTestResults`.

After adding or removing Python tests, force rediscovery using the exact argument in the live schema. UE 5.9 exposes `bForceRediscover` on `AutomationTestToolset.AutomationTestToolset.DiscoverTests`.

## Coverage

For every tool, add at least:

- one success test that verifies the documented effect or returned data;
- one test for a meaningful empty or not-found result;
- one test for every condition that raises.

Use nearby `Plugins/Experimental/Toolsets` tests as the canonical style source. C++ tests normally use `BEGIN_DEFINE_SPEC` and Python tests extend `ToolCallTestCase`.

## Headless fallback

When no Editor is running:

```text
UnrealEditor-Cmd.exe <Project>.uproject -ExecCmds="Automation RunTests AI.MyToolset;quit" -Unattended -NullRHI
```

Match the test prefix and flags already used by the project.

## Final review

Review the whole toolset after tests pass. Remove duplicate behavior and boilerplate, align names and types with neighboring tools, test late-added errors, and cut documentation that can be inferred from signatures.
