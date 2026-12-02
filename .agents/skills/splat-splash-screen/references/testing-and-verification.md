# Testing and verification

Use existing `Source/Splat.Tests/Splat.Tests.vbproj` (SDK-style net48, MSTest 4.5.2 at baseline). Do not migrate to xUnit or a different target to make tests pass. InternalsVisibleTo("Splat.Tests") already exists. The 106 TestMethod declarations in the inspected source are not a runtime test count; the historical 205 cases include DataRows. Read actual runner results.

| Test file | Coverage to preserve/extend |
| --- | --- |
| CommandLineParserTests.vb | Defaults, aliases, option order, invalid values, overflow, nullable size/location |
| SplatLauncherTests.vb | Validation order, injected presenter, codes, help, invalid images, disposal/file unlock |
| HelpTextTests.vb | Switches, version, defaults, examples and exit codes |
| ImageFileHelperTests.vb | Case-insensitive extension dispatch, no accidental suffix matches |
| ImageResizerTests.vb | Exact size, ARGB, opaque edges, transparent image, DPI independence |
| TransparencyKeyFinderTests.vb | All rows/columns, opaque candidate order, alpha and RGB fallback |
| ScreenGeometryTests.vb | Offsets, oversized windows, odd remainders |
| FadeSchedulerTests.vb | Step count, exact endpoints, monotonic timing, zero/max duration, invalid arguments |
| SplashRequestTests.vb | Argument validation, value storage, image disposal |
| TestHelpers/ | TemporaryDirectory, TestImages, TestEnvironment |

- Name tests Method_Scenario_Expected; use TestMethod/DataRow and Assert.ThrowsExactly where relevant; preserve strict VB options and XML docs conventions. Use deterministic synthetic images and isolated temp files, dispose all images/streams before deleting fixtures. Do not manipulate user files or rely on external image downloads. Test failure paths and verify the presenter is not called on help/errors.
- `TestEnvironment.RequireWindowsGdiPlus()` marks two tests inconclusive on non-Windows: `Resize_UniformOpaqueImage_HasNoSemiTransparentEdges` and `Resize_IgnoresSourceResolution`. They check real GDI+ behavior; do not count inconclusive as pass or remove the guard/expected pixel check just to pass Linux. Historical run: 203 pass, 2 inconclusive on net8/libgdiplus, not current net48 verification.
- No existing real-window integration tests. If adding them, use isolated STA threads/desktop, real message pump, bounded waits and deterministic cleanup; don't call Program.Main/Application.Exit in the unit-test process or redirect its console globally. Prefer child process with timeout, close only owned windows/process, test failure and normal shutdown. Use real Windows for HWND/GDI/console tests and manual rendering; compilation cannot demonstrate these behaviors.

## Windows verification (from repository root)

Use a Visual Studio Developer PowerShell with net48 targeting pack, NuGet, MSBuild and suitable .NET SDK. Check `Get-Command` for the tools first. If unavailable, report the blocker; do not install automatically or assume a fixed SDK path. Respect explicit static-only requests. The current AppVeyor uses nuget restore, MSBuild Release, dotnet test --no-build. Sonar explicitly sets GenerateResourceUsePreserializedResources=false; do not change resource settings to fit a sandbox. Build the actual solution, not a stale output.

```powershell
$solution = 'Source\Splat.sln'
$testProject = 'Source\Splat.Tests\Splat.Tests.vbproj'
& nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
& msbuild $solution /p:Configuration=Release /p:GenerateResourceUsePreserializedResources=false /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Release build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('Splat-tests-' + [Guid]::NewGuid().ToString('N'))
[void][IO.Directory]::CreateDirectory($results)
& dotnet test $testProject -c Release --no-build --no-restore --logger 'trx;LogFileName=results.trx' --results-directory $results
$testExitCode = $LASTEXITCODE
$trx = Join-Path $results 'results.trx'
if (-not (Test-Path -LiteralPath $trx -PathType Leaf)) { throw "No TRX produced (exit $testExitCode)." }
[xml]$xml = Get-Content -LiteralPath $trx -Raw
$counters = $xml.SelectSingleNode("//*[local-name()='ResultSummary']/*[local-name()='Counters']")
if ($null -eq $counters) { throw 'TRX counters missing.' }
$total = [int]$counters.GetAttribute('total')
$executed = [int]$counters.GetAttribute('executed')
$passed = [int]$counters.GetAttribute('passed')
$failed = [int]$counters.GetAttribute('failed')
$inconclusive = [int]$counters.GetAttribute('inconclusive')
$notExecuted = [int]$counters.GetAttribute('notExecuted')
Write-Host "Tests: total=$total executed=$executed passed=$passed failed=$failed inconclusive=$inconclusive notExecuted=$notExecuted; exit=$testExitCode"
if ($testExitCode -ne 0 -or $total -le 0 -or $executed -ne $total -or $passed -ne $total -or $failed -ne 0 -or $inconclusive -ne 0 -or $notExecuted -ne 0) {
    throw 'Test verification incomplete or unsuccessful; inspect the TRX outcomes.'
}
```

This is a manual reference workflow, not a bundled script; it assumes VSTest/TRX support and the current single target. If runner/logger changes, use its supported equivalent, keep logs and examine each outcome. Never claim 100% success with zero cases, failed, skipped, inconclusive, aborted or unavailable tests. Do not delete the result directory before inspection.

## Platform boundaries and manual matrix

- Linux may compile against net48 reference assemblies if tools are available. Any SDK-style surrogate, temporary targets or libgdiplus run belongs in an isolated scratch copy and must be reported separately. Never deliver those workarounds, pretend net48 ran on Windows, or add System.Resources.Extensions for convenience. Do not download/install dependencies without appropriate authorization.
- In Windows verify original and resized PNG/ICO (opaque/partial/transparent pixels), JPG/BMP/GIF with and without Resize; `/Location 0,Y`, `(0,0)`, signed coordinates, reversed option order, primary screen centering and high DPI; `/OnTop` against normal windows; `/Clickable` enabled/disabled; both fades, duration shorter than fade, zero FXDuration; no console, attached parent, redirection and help/error exit codes; repeated runs and early close, GDI resources and file unlock. Check actual native visual output; no screenshots or measurements fabricated.
- Report exact commands, configuration, target, tool/platform, build errors and warnings, actual counts, manual checks and blocked cases. If only static analysis was requested, do not restore, compile, or execute tests.
