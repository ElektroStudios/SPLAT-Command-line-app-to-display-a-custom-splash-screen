# SPLAT

## Mandatory Project Skill

Use `splat-splash-screen` for all work on SPLAT: implementation, review, bug fixes, refactoring, optimization, testing, documentation, build and release preparation.

Select exactly one local copy, using the native skill discovery mechanism where available:

- OpenAI Codex and compatible agents: `.agents/skills/splat-splash-screen/SKILL.md`.
- Claude Code: `.claude/skills/splat-splash-screen/SKILL.md`.
- Other agents: prefer their supported discovery mechanism; otherwise use the `.agents/skills/` copy.

If the preferred copy is unavailable, use the alternative if accessible. Do not load both versions of the same skill or substitute instructions from another project. Resolve all references relative to the selected skill directory. Read the applicable reference documents and Definition of Done. If neither copy is accessible, report this limitation rather than inventing instructions.

## Non-negotiable requirements

- Preserve the net48 WinExe, custom STA entry point, CLI switches/exit codes, alpha and color-key rendering paths, image ownership, positioning, timer/fade behavior and native resource lifetime.
- Keep the utility lightweight. Preserve the testable core, avoid unrelated modernization, and never rely on default form instances or change the Windows rendering contract without evidence.
- Use the actual working tree and project settings; preserve the classic project registrations and existing NuGet/resource policy. Explicit user instructions take precedence, including static-only work; preserve unrelated local changes.
- Use isolated temporary files and bounded Windows tests; never terminate the test runner or unrelated processes. Report actual results, including skipped, inconclusive, failed and blocked tests. Portable substitutes do not verify native Windows behavior.
- Never commit, push, publish or release without explicit authorization. Keep the two technical skill copies byte-identical. `NOTES.md` is private local material, not a skill reference: never stage it or copy it to the other skill. Do not alter `.gitignore` to enforce this unless asked.
