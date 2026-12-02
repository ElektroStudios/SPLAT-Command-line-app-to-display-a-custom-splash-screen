---
name: splat-splash-screen
description: Maintain SPLAT, the VB.NET net48 Windows command-line splash screen utility. Use for code reviews, fixes, CLI switches, image decoding and resizing, alpha-blended windows, fades, native interop, tests, documentation and releases; revisar, corregir, refactorizar, optimizar, crear tests, transparencia y efectos.
---

# SPLAT development workflow

Maintain a small, reliable Windows splash-screen executable for use by installers, scripts and automation. Preserve the existing command-line contract, both rendering paths, and predictable process termination. No broad modernization simply because the project is legacy.

## Mandatory workflow

1. Establish the authoritative working tree, user changes, target framework, solution, project registrations and exact task scope. Read [repository and standards](references/repository-and-standards.md). Inspect the actual source before editing; the historical baseline is not a substitute.
2. Read [lessons and regressions](references/lessons-and-regressions.md) before making changes and before delivery. Treat open risks as hypotheses until verified, not as permission for unrelated fixes.
3. Read the relevant references below in full; for cross-cutting changes read all affected references. Map call sites, ownership, CLI compatibility and both rendering paths before changing shared logic.
4. Add or adapt focused regression tests in the existing MSTest project. Use the existing testable core and injected presenter instead of making real windows or calling the executable entry point inside unit tests.
5. Verify according to [testing and verification](references/testing-and-verification.md). Respect static-only requests; distinguish source inspection, compilation, portable substitute tests and real Windows runtime tests. Do not invent results.
6. Follow [delivery and release](references/delivery-and-release.md). Preserve unrelated changes, do not commit or push, and provide an English commit title/body after code changes. Reply to the maintainer in Spanish unless asked otherwise.

## Reference map

- [CLI and launcher](references/cli-and-launcher.md): options, precedence, output, exit codes, image ownership.
- [Image processing and transparency](references/image-processing-and-transparency.md): image selection, ARGB, resizing, color keys and resource limits.
- [Window lifecycle and effects](references/window-lifecycle-and-effects.md): positioning, topmost, clickable, timer, fade and message pump.
- [Native interop and resources](references/native-interop-and-resources.md): layered-window ABI, GDI lifetime and console attachment.
- [Testing and verification](references/testing-and-verification.md): real test layout, Windows checks and build commands.

## Definition of Done

- The requested behavior is correct without regressing existing scripts, image formats, option order, geometry, lifetime or output.
- Both alpha and non-alpha paths have been considered; failure and early-close paths release owned resources.
- Source and project registrations match; net48 compatibility, current resource policy and existing file conventions are preserved.
- Tests cover the defect or feature, or the reason they cannot be added is explained. Report actual build/test counts and platform limitations, not historical numbers.
- Help, README, version and changelog agree when a release change is in scope. No unrelated files, secrets, private notes or generated output in the delivery.
