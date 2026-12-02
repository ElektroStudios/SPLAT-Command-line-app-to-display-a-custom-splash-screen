# Repository and engineering standards

## Inspected baseline

Repository: https://github.com/ElektroStudios/SPLAT-Command-line-app-to-display-a-custom-splash-screen

Branch `master`, commit `5e34eeae9ff6370d9dbf9a831697f8419541df8b`, version `1.9.0.0`. This is a snapshot, not a version pin. Prefer the maintainer's current local/archive files over an older remote checkout; inspect differences before editing. The README calls this a legacy project; v1.9 already extracted the core, so preserve that improvement without unnecessary rewrites.

| Actual path | Role |
| --- | --- |
| `Source/Splat.sln` | Classic solution, Debug/Release Any CPU |
| `Source/Splat/Splat.vbproj` | Classic VB WinExe, net48, AnyCPU, Prefer32Bit false |
| `Source/Splat/Program.vb` | STA custom entry point, console and WinForms hosting |
| `Source/Splat/Core/` | Parser, launcher, options, image processing, geometry, fade schedule and exceptions |
| `Source/Splat/Splat.vb` | Main form, non-alpha rendering, timer and alpha child lifetime |
| `Source/Splat/AlphaBlendedForm.vb` | Layered-window per-pixel alpha rendering |
| `Source/Splat/NativeMethods.vb` | Console, User32 and GDI32 interop |
| `Source/Splat.Tests/Splat.Tests.vbproj` | SDK-style net48 MSTest, reference to app |
| `Source/Splat/My Project/AssemblyInfo.vb` | AssemblyVersion, AssemblyFileVersion, InternalsVisibleTo |
| `Source/Splat/app.config` | Framework startup configuration (lowercase filename) |
| `README.md`, `Docs/CHANGELOG.md` | Usage, switches, examples, release history |
| `.github/workflows/build.yml`, `appveyor.yml` | Windows build/analysis/test/artifact pipeline |

- Main startup object is `Splat.Program`, `MyType=WindowsFormsWithCustomSubMain`; retain WinExe, not ConsoleExe. No production PackageReference or packages.config in this snapshot. No declared System.Resources.Extensions. Tests use Microsoft.NET.Test.Sdk 18.11.0, MSTest.TestAdapter and MSTest.TestFramework 4.5.2. Verify current versions, do not downgrade or migrate unsolicited.
- Main project has explicit Compile entries; add new files there and preserve DependentUpon, resources and settings. Test project is SDK-style; do not duplicate implicit includes. Both projects target net48, not .NET 8/10. Check all affected configurations.
- VB source is UTF-8 BOM with CRLF in the provided working copy. Preserve actual encodings, line endings, formatting, regions and generated files; respect .gitattributes. Avoid gratuitous whitespace diffs.
- Use English identifiers, UI text, diagnostics, XML documentation and comments; Spanish discussion with maintainer. Use Option Strict On, Option Explicit On, Option Infer Off per handwritten file (legacy project defaults differ: Strict Off, Infer On). Do not globally change those defaults without scope approval.
- Explicit types, deterministic control flow, fail-fast ArgumentNullException/ArgumentOutOfRangeException for invalid API inputs; user-facing invalid CLI inputs get their established error codes. Use StringComparison.Ordinal/OrdinalIgnoreCase as appropriate and invariant numeric parsing. Prefer iterative traversal, no needless LINQ in hot pixel paths, and no new dependencies just to simplify code.
- Use Using/Try Finally and explicit ownership for Image, Bitmap, Graphics, ImageAttributes, timers and unmanaged handles. Avoid unsafe global shared state; use ConfigureAwait(False) only in context-independent library work, never for a continuation that directly updates WinForms. Keep GUI work on STA/UI thread.
- No Span/Memory-only APIs or modern .NET helpers unavailable on net48. Validate official SDK declarations for interop, not guessed signatures. Document members in Microsoft-style XML, not decorative dashed separators; preserve existing generated code and legacy style unless specifically requested.
- Keep Splat and AlphaBlendedForm designer/resx structure intact unless task requires a targeted edit; verify designer availability in VS when possible. The layered form is constructed programmatically, so do not blindly call its legacy InitializeComponent (it sets opacity and other unrelated defaults).
