# Unity CLI commands for UI work

These are the `unity-cli` commands a UI build uses, with the Unity CLI 1.0.1 or later and the `com.unity.pipeline` package 1.0.0 or later, plus the UI-specific notes (capture size and source, Editor window captures, eval examples per framework). `unity-cli` is the reference: load it when a command here fails, when the CLI can't reach the Editor, or for anything not listed. To find a command that isn't here, search for it with `unity command --query <term>` instead of reading help output.

Paths in the commands are relative to the Unity project folder. Unity doesn't import `Temp/`, so captures and scratch scripts there never reach the user's assets.

## Contents

- Commands
- Running them
- Exit codes
- Play mode
- Captures
- Compile and Console
- Eval
- Tests and packages

## Commands

| Task | Command |
|---|---|
| Check the Editor is connected | `unity status` (state `ready`) |
| Compile | `unity recompile` |
| Run C# | `unity command script eval --file <f>` |
| Read the Console | `unity command console status` for the `cursor` and counts, then `unity command console get -- --since <cursor> --level error` for messages |
| Play mode state | `unity command editor status` (`playMode` is `stopped`, `playing` or `paused`) |
| Keep Play mode running unfocused | `unity command editor set_auto_tick` and `unity command editor.playmode set_run_in_background`, before every `editor.playmode start` |
| Enter Play mode | `unity command editor.playmode start`, then `unity status --until-ready` |
| Check frames advance | `unity command job wait -- --condition '{"member":"UnityEngine.Time.frameCount","op":"changed"}' --timeout 10` |
| Leave Play mode | `unity command editor.playmode stop`, then `unity command editor.playmode set_run_in_background -- --enabled false` and `unity command editor set_auto_tick -- --enabled false` |
| Capture the Game view | `unity command capture game_view -- --source screen --width <w> --height <h> --output-path Temp/UIReview/<name>.png` |
| Capture Editor UI | `unity command capture editor_window -- --window <title or type> --output-path Temp/UIReview/<name>.png` (not in batch mode) |
| Tests | `unity command test run -- --mode playmode --filter <TestClass> --async-tests true`, then `unity command test status` |
| Packages | `unity command package add -- --name <name> --confirm true`, then `unity command package status` |

## Running them

- Put the Editor command's own flags after a `--` fence, as the table does. `unity command` reads some flags itself wherever they appear (`--timeout` in seconds, `--project-path`, `--format`, and the other global flags), so a same-named Editor parameter before the fence never reaches the Editor. A single flag that no CLI option shares, such as `--file`, works without the fence.
- Parameter names use hyphens (`--async-tests`, `--output-path`, `--interval-ms`); underscores are rejected.
- Don't send the output to `/dev/null` or cut it by line position: the CLI can print a warning line before the header, so grep the output for the word you want (`completed`, `playing`, `error`). When you parse `--format json`, read stdout alone, because stderr carries diagnostics that break a JSON parser.
- If more than one Editor may be open, add `--project-path <project>` to every call, so the commands reach this project's Editor.

## Exit codes

Branch on the exit code, not on the message text:

| Code | Meaning | What to do |
|---|---|---|
| `6` | The command failed; for `unity recompile`, the scripts have compile errors | Read the errors and fix them |
| `12` | No Editor answered | Run `unity status`: it reports Safe Mode and its compile errors. Otherwise ask the user to focus the Editor or open the project |
| `13` | The Editor has no command by that name | Search with `unity command --query <term>`; the project's Pipeline package may be older |
| `14` | The request timed out, and the command may still be running in the Editor | Rerun a read-only command (`status`, `console get`, `capture`) once with a longer `--timeout`. Don't resend a command that changes the project, such as a `script eval` that creates objects, because the first call may still finish and the second would run it again. Check its result first (the scene, the Console, `editor status`) and resend only what didn't happen |
| `17` | The Editor is busy: loading, compiling, reloading, or in Safe Mode | Wait a few seconds and retry |
| `18` | A dialog blocks the Editor | List and answer it with `unity command editor dialog`, or ask the user, then retry. If the command had already timed out behind the dialog, check its result before you retry, because it may still run once the dialog closes |

## Play mode

- Read `editor status` before you change anything. If the Editor is already playing or paused, the session is the user's: read it, but don't change its settings, enter, or stop it.
- Turn on auto tick and Run In Background before every `editor.playmode start`. Without both, an unfocused Editor stays on frame 1.
- Run In Background ships in builds, so use the command, which records the project's value: after `editor.playmode stop`, `--enabled false` puts that value back. Turn auto tick off too, because it persists.
- `editor.playmode start` drops the connection while the domain reloads. Run `unity status --until-ready` before the next command, instead of polling.
- Before you trust a capture, run the frame check: `met: true` proves the game is advancing, and `timedOut: true` means it's frozen at frame 1.

## Captures

- **Game view size:** `--width` and `--height` default to 1280×720, and the capture is scaled to that size, so a Game view of another shape comes out stretched with no warning. Pass the Game view's own size, which `return UnityEditor.Handles.GetMainGameViewSize();` returns through `script eval` in Edit and Play mode. Don't use `UnityEngine.Screen.width` from eval: it reports whichever Editor view has focus.
- **Game view source:** keep `--source screen`, and pass it explicitly, because its default has changed between package versions. It's the only source that shows a Screen Space - Overlay canvas, the usual uGUI HUD, in every render pipeline. `--source camera` draws Overlay UI only under URP or HDRP and only for a camera that renders to the screen; otherwise it leaves the UI out without a warning, which the default `--overlay auto` does under the Built-in Render Pipeline.
- **Locked screen:** a `screen` capture on a locked desktop can come back as one flat color with no error. Treat a single-color capture as suspect. `--source camera` works on a locked desktop, but it can leave out Screen Space - Overlay canvases, as the source note above says.
- **Editor UI:** capture the open window by its title or type with `capture editor_window`. It needs a visible Editor, so it fails in batch mode.

## Compile and Console

- `unity recompile` imports new and changed files, compiles, waits until compilation finishes, and prints each compile error with its file and line. It exits `0` when the scripts compile, `6` for compile errors, and `12` when no Editor answered, so whether the code compiles is unknown.
- Never run `console clear`: it also deletes the user's own Console entries. Older warnings stay in the Console and look current, so note the `cursor` from `console status` before a step and read only what came after it with `console get -- --since <cursor>`.

## Eval

`script eval --file Temp/<name>.cs` runs C# and prints its `return` value. The file has no `using` lines, so write fully qualified type names and call extension methods as static methods. Use `FindAnyObjectByType`; `FindFirstObjectByType` is deprecated. For example, to read a size in Play mode:

- **Any framework:** `UnityEngine.Object.FindAnyObjectByType<HUDController>()` reaches the controller script, so you can call its state methods or read its values.
- **uGUI:** `return ((UnityEngine.RectTransform)UnityEngine.GameObject.Find("HealthBar").transform).rect.size;` after `UnityEngine.Canvas.ForceUpdateCanvases();`.
- **UI Toolkit:** `UnityEngine.UIElements.UQueryExtensions.Q(root, "health-bar").layout.size`, where `root` is the panel's root element.
- **IMGUI:** there's no element to read; check that the window or component is open and enabled, and read the values it draws from.

## Tests and packages

- Test status says `running`, then `completed: <passed>/<total> passed`; `--format json` adds each failure's message.
- After `package add`, poll the package status until it says `completed`; `idle` means the add never started, so check the add's output. Leave out `--wait`: the domain reload after the install drops the connection, and the command reports a network error even when the install works.
