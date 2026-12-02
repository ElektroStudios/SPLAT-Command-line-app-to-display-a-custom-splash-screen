# Lessons, regressions and open review candidates

Read this before editing and before delivery. The source of truth is the current worktree. History consulted through 21 commits on master ending `5e34eeae9ff6370d9dbf9a831697f8419541df8b`, plus the maintainer-provided original design conversation. Do not treat historical assistant claims as independently verified executions.

## Confirmed historical changes to preserve

- `d0b8b7e3fcce834cf233bff0339b5650e3bc8ed2` (v1.9): extracted testable Core, custom STA Program.Main, introduced exit codes and tests. Do not move CLI validation back into form Load, read default My.Application arguments there, or terminate process on help via End. No hardcoded debug image paths.
- `/?` was mistaken for a missing image; help now precedes file validation and does not create a window. Errors and help used to trigger a second NullReferenceException dialog; keep exactly the intended output. Missing valued switch and corrupt/empty/non-image input must yield stable error codes, not crash.
- `/Location 0,Y` was treated as absent for PNG/ICO; use nullable Point. `/Resize` used to reset `/Location` on non-alpha; parse then apply final geometry. Do not use zero coordinates as sentinel.
- `/OnTop` used to reference a different default form; pass the actual options to AlphaBlendedForm. `/Clickable` previously returned HTCAPTION and started dragging; use WM_LBUTTONDOWN in alpha path, client click for PictureBox. v1.8 claimed a fix but v1.9 corrected the behavior again; test real Windows rather than relying on changelog wording. `c972ae90c6e0fe854d290fa78df8e4d0084a3a5d` introduced GIF support.
- Fade previously consumed a CPU core via busy waiting and re-fired close timer during fade-out if FXDuration > Duration. Keep monotonic elapsed time, stop timer first, no unnecessary waits for PNG/ICO. DoEvents loop remains a reentrancy risk, not the desired final architecture by itself.
- Transparency key formerly scanned the image per known color; use one visible RGB scan and deterministic fallback. Preserve TileFlipXY and exact resize dimensions, no +1-pixel edge workaround. Historical tests under libgdiplus had two inconclusive cases; do not erase them or misreport them.
- `fcb1abf2f7ff7f99a2d82531383a006894ef9773`: changelog includes AttachConsole access-denied fallback to message box; preserve the behavior while testing other console conditions. `0cb35d6cb06640f310ced2c0051f63046053d457`: CI runs tests, excludes test output and Sonar uses GenerateResourceUsePreserializedResources=false. No packages.config or System.Resources.Extensions in current app. Do not restore them or port a different project's build flags.
- README still describes the source as legacy/not to be refactored; preserve its wording unless documentation/maintenance policy is in scope. Keep user-directed fixes focused and avoid unsolicited redesign.

## Current static review candidates (not reproduced)

| Priority | Evidence and investigation |
| --- | --- |
| High | `AlphaBlendedForm.SelectBitmap`: unchecked GetDC/CreateCompatibleDC/SelectObject results, cleanup assumes valid previous selection, acquisition before Try. Audit failure-safe ownership and original error preservation; check actual premultiplied source surface used by UpdateLayeredWindow. |
| High | `SplatLauncher.Run` only catches SplashImageException during CreateRequest, not presenter exceptions (e.g. UpdateLayeredWindow failure). Test native failure reporting and partial form cleanup; preserve exit contract or explicitly document new errors. |
| High | `Splat.Fade` pumps Application.DoEvents during synchronous Load/Tick. Reentrancy and close during load/transition need real tests; no timer restart or disposed access. A timer-driven design is a possible future improvement, not approved by this skill. |
| Medium | `Splat_Load` sets the coordinator Opacity=1 and Size(0,0) before alpha branch; native minimum bounds can differ from requested size. Verify no tiny/extra visible window and cleanup after partial initialization. Non-alpha StartPosition.CenterScreen versus explicit Location also deserves actual Windows checks. |
| Medium | `CommandLineParser.ParseSize` accepts huge positive Int32 dimensions; ImageResizer and RGB HashSet can allocate large buffers. Check safe upper bounds and overflow, preserve normal image behavior and error mapping. `GetVisibleRgbValues` uses y*Stride in Int32 for pointer offset; verify range/sign if optimizing. |
| Medium | Source RGB selection cannot prove absence of the chosen key after interpolation, compositing or GIF animation. Investigate actual rendered colors before claiming perfect transparency. |
| Medium | `Program.Main` treats every AttachConsole failure other than ERROR_ACCESS_DENIED as normal console output. Test no-parent-console and redirection; distinguish already-attached from actual access failure. |
| Low | Help/README say missing arguments are exit 1, but zero arguments deliberately show help with exit 0. Clarify documentation if requested. Help banner only shows major/minor even though assembly version has four parts; do not change casually. |

Review candidates are not confirmed bugs merely because they appear here. Reinspect current code, reproduce when feasible, add meaningful regressions, and only fix within requested scope. Do not conflate native error handling with argument errors or treat unrelated changes as part of a skill-only delivery.
