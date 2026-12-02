# CLI contract and launcher

`Program.Main(args)` (STA) delegates to `SplatLauncher.Run(arguments, output, showSplash)`. `CommandLineParser.Parse` produces `SplatOptions`; `CreateRequest` loads/prepares the image and hands an owned `SplashRequest` to the injected presenter. Preserve this dependency direction: core must not show MessageBox, call Application.Exit/End, read My.Application.CommandLineArgs or require a desktop.

## User-facing grammar

| Switch | Value/default |
| --- | --- |
| `/Duration` | Integer milliseconds >= 1; default 5000 |
| `/FXDuration` | Integer milliseconds >= 0; default 1500 |
| `/Resize` | Two positive integers separated by x or X; absent = original size |
| `/Location` | Two signed Int32 coordinates separated by comma; absent = centered |
| `/FadeIN`, `/FadeOUT` | Boolean flags; default false; ignored for PNG/ICO |
| `/Clickable`, `/OnTop` | Boolean flags; default false |
| `/?`, `-?`, `/h`, `-h`, `/help`, `-help`, `--help` | Help, case-insensitive, anywhere |

- No arguments or a recognized help token anywhere returns help and success without opening a file or invoking the presenter; help wins over malformed switches. Null collections/items are API contract violations, not normal CLI tokens.
- First non-help token is the image path (trimmed); subsequent switches are case-insensitive. Valued switches consume the following token; no `:value` or `=value` syntax unless explicitly introduced. Unknown switches, missing values, numeric overflow, zero/negative dimensions and malformed tokens are errors. Invariant NumberStyles.None for sizes/durations, AllowLeadingSign for coordinates; preserve strict component parsing and duplicate valued-switch last-wins behavior. Do not parse using locale-specific decimal or thousands separators.
- Preserve nullable Size/Location: `(0,0)`, `(0,Y)` and negative screen coordinates are explicit positions, not absence. Apply all options after parsing; ordering Resize/Location must not affect placement. Don't reinterpret `/Resize 200` as a square.
- Validate argument grammar before File.Exists, then image decoding/preparation before presenting. Missing file or directory passed as file -> code 2; invalid/empty/corrupt image -> code 3. File.Exists alone cannot distinguish every access or path error; do not expand guarantees silently.
- `SplatExitCode`: Success=0 (including help), InvalidArguments=1, FileNotFound=2, InvalidImage=3. Propagate the presenter's returned code. Keep `HelpText`, README and tests in sync. `HelpText.Value` derives major/minor from assembly metadata; don't hardcode versions.
- `Run` validates injected TextWriter and Func arguments; does not dispose caller's writer. `Using request` disposes owned image after presenter completion or exception; presenter borrows it only for its synchronous lifetime. Preserve deterministic cleanup on image processing failures and avoid double ownership. Source Image.FromFile can hold the file until disposed; alpha path replaces it with a detached bitmap and disposes original. Verify file release after completion/failure.
- Preserve `Program.Main` console behavior: AttachConsole to parent, write via Console.Out on success or non-access-denied failure, otherwise collect text into StringWriter and display it once via MessageBox. No dialog for empty output/successful splash. The exact no-console case is a known review candidate; do not promise all help is visible without testing. Use no second error dialog after help/invalid args. See native interop reference.
