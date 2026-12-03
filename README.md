# .NET Agent Skills

Reusable agent skills for .NET development, including Visual Basic .NET, C# and Windows desktop applications. Each skill is independent and intended for use in existing projects without imposing a particular application architecture or target framework.

| Skill | Purpose |
| --- | --- |
| [vbnet-best-practices](skills/vbnet-best-practices/SKILL.md) | Language semantics, compatibility, correctness and code review. |
| [vbnet-async](skills/vbnet-async/SKILL.md) | Asynchronous programming, cancellation and threading. |
| [vbnet-docs](skills/vbnet-docs/SKILL.md) | XML documentation and maintainable API comments. |
| [vbnet-xunit](skills/vbnet-xunit/SKILL.md) | Regression tests and xUnit practices for VB.NET. |

| [dotnet-winforms](skills/dotnet-winforms/SKILL.md) | Windows Forms lifecycle, layout, painting, UI threading and testing in C# or VB.NET. |
| [dotnet-wpf](skills/dotnet-wpf/SKILL.md) | WPF XAML, binding, dependency properties, resources and Dispatcher threading in C# or VB.NET. |

## Usage

Copy the desired skill directory into the skills directory supported by your coding agent, such as `.agents/skills/` or `.claude/skills/`. Keep the `SKILL.md` filename and the containing directory name intact.

These skills apply to both classic .NET Framework and modern .NET projects where the relevant APIs are supported. They do not require a separate runtime, scripts, credentials or network services.

## License

MIT. See [LICENSE](LICENSE).
