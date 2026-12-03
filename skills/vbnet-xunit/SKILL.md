---
name: vbnet-xunit
description: Create and review xUnit tests in Visual Basic .NET for regressions, edge cases, exception contracts, asynchronous methods and deterministic behavior. Use when a VB.NET project uses xUnit or the user requests xUnit tests; preserve other test frameworks when already established.
---

# xUnit testing for Visual Basic .NET

## Establish the test environment

- Inspect the test project, target frameworks, package references and runner configuration. Distinguish xUnit v2 and v3; do not silently migrate the framework or add packages without a reason. Ensure the chosen version supports the actual target frameworks.
- Respect existing test conventions and use the repository's real build/test commands. Classic .NET Framework and Windows desktop tests may require a Windows runner, reference assemblies, and the appropriate MSBuild or test host.
- Use xUnit only when it is already used or requested; do not replace MSTest, NUnit or another established framework merely because this skill is installed.

## Write meaningful tests

- Prefer tests that would fail on a plausible implementation defect: invalid inputs, boundary values, overflow, empty data, repeated operations, culture-sensitive behavior, cancellation, resource cleanup and regressions. Use positive tests when they establish an important contract or distinguish failure modes.
- Use `<Fact>` for single cases and `<Theory>` with `<InlineData(...)>` or suitable member data for parameterized cases. Ensure arguments and expected values actually exercise the behavior under test.
- Keep tests independent and deterministic. Use a unique temporary directory for filesystem tests and clean it up with `Try ... Finally`. Do not modify user files, global configuration or shared caches. Avoid arbitrary delays, network services and time-of-day assumptions unless explicitly required by integration tests.
- Use precise assertions (`Assert.Equal`, `Assert.True`, `Assert.False`, `Assert.Null`, `Assert.NotNull`, `Assert.Contains`, `Assert.Throws`) and the overloads available in the installed version. For exceptions, check the exact type when contractually required and relevant properties such as `ParamName` rather than localized message text.
- For async tests return `Task` from an `Async Function`, await the operation and use `Assert.ThrowsAsync` for task failures. Do not use `Async Sub` tests. Use synchronization signals rather than sleeps for concurrency tests.
- Use appropriate STA execution and a message pump when testing real Windows UI components; respect thread ownership, dispose controls and avoid relying on screen coordinates or global input. Keep platform-specific tests isolated and use the runner's supported skip mechanism if needed.
- Do not use reflection or expose private implementation details merely to inflate coverage. Prefer public behavior or existing internal test seams; avoid mocking the code under test.

## Example

```vb
Imports Xunit

Public Class IdentifierTests

    <Theory>
    <InlineData("  ABC  ", "ABC")>
    <InlineData("", "")>
    Public Sub NormalizeIdentifier_TrimsWhitespace(value As String, expected As String)
        Assert.Equal(expected, Identifier.NormalizeIdentifier(value))
    End Sub

    <Fact>
    Public Sub NormalizeIdentifier_RejectsNothing()
        Dim exception As ArgumentNullException =
            Assert.Throws(Of ArgumentNullException)(
                Sub() Identifier.NormalizeIdentifier(Nothing))
        Assert.Equal("value", exception.ParamName)
    End Sub

End Class
```

The example assumes an existing `Identifier.NormalizeIdentifier` API. Adapt to the actual production code and its contract.

## Validation

Run focused tests and the full relevant suite. When fixing a bug, demonstrate that the regression test fails before the fix and passes afterwards when practical. Do not report successful tests that were not executed; verify that the runner discovered a nonzero number of tests. Report failures or unavailable platform/toolchain requirements.

## References

- https://xunit.net/
- https://learn.microsoft.com/dotnet/core/testing/unit-testing-best-practices
