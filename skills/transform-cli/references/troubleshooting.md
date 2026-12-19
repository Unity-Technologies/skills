# Troubleshooting

Relative paths in this file resolve to the skill directory, the folder above `references/`.

Run `unity transform doctor --json` first: it checks the SDK, its runtime, the libraries it needs, a session start, the license and the GPU, and each failed check names its fix. Then read the per-session log: `unity transform session logs --session <id> --all` (also after the session closed), or `~/.transform/logs/<id>.log`. It holds each CLI command and each script's source next to what the SDK printed; the host's stdout, stderr and tracebacks go there and nowhere else. [Diagnose a problem](https://docs.unity.com/en-us/transform-cli/diagnose.md) says more.

Each section below gives the action for each error and links the docs page with its cause and the full fix. Where the fix changes the user's machine (a license, a command that needs root or administrator rights, a system setting), tell the user and ask first.

## Contents

- [Reporting a bug](#reporting-a-bug)
- [Starting a session](#starting-a-session)
- [The SDK and its runtime](#the-sdk-and-its-runtime)
- [Licenses](#licenses)
- [Running sessions](#running-sessions)
- [The UI and rendering](#the-ui-and-rendering)
- [Scripts and the scene](#scripts-and-the-scene)
- [Removed spellings](#removed-spellings)

## Reporting a bug

When neither `doctor` nor the log explains the failure and it looks like a bug in the CLI or the SDK rather than in the script, suggest the user report it with `unity bug --area transform` (Unity CLI 1.0.0-beta.15 or later). It sends their system information and logs to Unity, so don't run it without asking. Give the user the id of the session that failed (`data.sessionId`) for the description, and suggest attaching the end of that session's log: save it with `unity transform session logs --session <id> --tail 5000` and pass the file to `--attachments`. Never suggest attaching `~/.transform/logs/<id>.log` itself: an attachment is sent whole and unredacted, a log can run to hundreds of MB, and it holds each script's source and the file paths it used. [Report a bug](https://docs.unity.com/en-us/transform-cli/report-a-bug.md) has the steps.

## Starting a session

[Troubleshooting sessions](https://docs.unity.com/en-us/transform-cli/troubleshooting-sessions.md)

| Error text | Action |
|---|---|
| `The host of session <id> exited before its bridge on port <port> came up.` (`SESSION_START_FAILED`, exit 1) | Read the traceback at the end of the error, or `session logs --session <id> --all`, and fix what it names. A missing license or system library is reported as `NO_LICENSE` / `MISSING_LIBRARY` instead. |
| `The host of session <id> did not become ready on port <port>.` (`SESSION_START_FAILED`, exit 1) | Retry once: the 60-second limit is usually a slow floating license server, or antivirus scanning the SDK on first load. If it times out again with a floating license, run `unity transform license server status`. |
| `No session is running. Start one with 'unity transform session new'` (`NO_SESSION`) | Run `unity transform session new --name <job>` first, then pass `--session <job>`. |
| `Session <id> was started by an older CLI that would run the script without its arguments` (`SESSION_OUTDATED`) | If the old session holds edits, save them first with `scene export <new file>.pxz --session <id>`, start a new session (`session new --name <job>`) and load them with `scene open <new file>.pxz --session <job>`; re-importing the source would drop them. With no edits, start a new session and re-import the source. For a one-shot script, pass `--isolated` instead. |
| `Session <id> was started by an older CLI that can't save or reuse a camera`, or `can't render with an orthographic camera` (`SESSION_OUTDATED`) | `scene screenshot` rendered nothing. If the old session holds edits, save them first with `scene export <new file>.pxz --session <id>`, start a new session (`session new --name <job>`) and load them with `scene open <new file>.pxz --session <job>`; re-importing the source would drop them. With no edits, start a new session and re-import the source. A camera file already saved still fits the same model in the same place. |

## The SDK and its runtime

[Troubleshooting the SDK and Python runtime](https://docs.unity.com/en-us/transform-cli/troubleshooting-sdk.md)

| Error text | Action |
|---|---|
| `The Asset Transformer SDK could not load: <library> is missing` (`MISSING_LIBRARY`) | Linux only. Tell the user which packages the message names. `liblber-2.5.so.0` means Ubuntu 24.04 with SDK 2026.5 or earlier: install SDK 2026.6 or later (`unity transform sdk install`), or run in an `ubuntu:22.04` container. |
| `The Asset Transformer SDK needs the Microsoft Visual C++ Redistributable (x64)` | Windows only. Tell the user to run the `vc_redist.x64.exe` the message names, from the SDK's `bin\` folder; it needs administrator rights. |
| `Not an Asset Transformer SDK install (no pxz.pyd/pxz.so under ...)` (`SDK_INVALID`, exit 2) | Point at the SDK root or its `bin/` folder. |
| `This SDK has no Python runtime yet` or `This SDK's Python runtime is incomplete` (`NO_RUNTIME`, exit 4) | Run the `sdk install` command the message names, the same one `unity transform sdk status` prints beside each SDK whose runtime is `missing` or `incomplete`; it rebuilds an incomplete runtime. Nothing is downloaded twice. `--force` rebuilds a runtime that shows `ready`, and downloads a downloaded SDK again. |
| `The SDK is registered, but setting up its Python runtime failed`, with a connection or download error | Set `HTTPS_PROXY` (and `PIP_INDEX_URL` for an internal PyPI mirror) in the shell's environment, not `~/.transform/.env`, which these aren't read from, then re-run the same `install`. |
| The same error, naming a package with no build for this platform | No fix: tell the user, with the package name, and suggest reporting it. |
| `CHECKSUM_MISMATCH` from `sdk install` | Retry once. If it fails again, a proxy is the usual cause: tell the user. |
| `A file in the runtime is past Windows' 260-character path limit` | Tell the user to enable long paths (`LongPathsEnabled` = 1, as an administrator) or use a shorter home folder, then re-run the same `install`. |
| `Failed to spawn session host: 'uv' was not found on PATH` | A source checkout runs the host through uv: install uv, or use a release build. |
| `~/.transform/sdks.json can't be read` or `~/.transform/config.json can't be read` (`CONFIG_INVALID`, exit 1) | Tell the user the file in `data.configFile` has to be fixed or moved aside by hand; no command rewrites it. Moved aside, register the SDKs again (`sdk install --path <dir> --name <name>`) and set the default (`sdk use`). |

## Licenses

[Troubleshooting licenses](https://docs.unity.com/en-us/transform-cli/troubleshooting-licenses.md). The error codes `NO_LICENSE`, `SDK_SHARED_MEMORY_LEFT`, `LICENSE_SERVER_UNREACHABLE` and `SDK_INSTANCE_LIMIT` have their actions in exit-codes.md too. Every fix here changes the user's machine, so tell them and ask first; never run `license activate` to clear an error that isn't a missing license.

| Error text | Action |
|---|---|
| `The Asset Transformer SDK has no license to run with` (`NO_LICENSE`) | Run `unity transform license status` and tell the user its `why not:` line and `valid:` dates. Usually the fix is `license server set <host:port>` for the organization's floating license server, else `license activate <path>` for a license file they received. |
| `The Asset Transformer SDK keeps relaunching PiXYZFinishInstall` (`NO_LICENSE`), or `The license folder (…) already holds …` | Linux: a license file was copied into the SDK's license folder by hand. Tell the user to move it out of the folder the message names, then run `unity transform license activate <path>`. |
| `The Asset Transformer SDK can't start another instance on this machine` (`SDK_INSTANCE_LIMIT`, exit 7) | Close a session you started and no longer need (`session list`, then `session close --session <id>`) and retry. If none is yours, tell the user; don't close other jobs' sessions. |
| `The SDK's license installers left … taken in /dev/shm (…)` (warning) | Linux. Tell the user: once no session and no other program using the SDK runs, the `rm -f` command the message names frees them. It needs root; don't run it while other jobs' sessions run. |
| `The Asset Transformer SDK can't create its shared memory: Create shared memory failed` (`SDK_SHARED_MEMORY_LEFT`, exit 4), or on macOS `The SDK's license installers left … taken in shared memory (…)` | Don't run `license activate`: the license may be fine. Tell the user: once no session and no other program using the SDK runs, the command the message names removes them (it needs root), or restarting the machine does. |
| `The floating license server didn't answer` (`LICENSE_SERVER_UNREACHABLE`, exit 6) | Tell the user the reason that follows the text; the fix is `license server set <host:port>` with the right address, or `license server unset` to go back to the installed license. |
| `The license file <path> still names the license server <host:port>` (warning from `license server unset`) | Tell the user: `unity transform license activate <path>` with their license file puts it back. |
| `<step> needs elevation, which asks for approval, and prompts are forbidden here (UNITY_NON_INTERACTIVE)`, or on macOS and Linux `<step> needs administrator rights, and sudo needs your password for them, which it can't ask for: <reason>` (`COMMAND_FAILED`) | Tell the user to run `license activate <path>` themselves: from a terminal opened with Run as administrator on Windows, or in a terminal on macOS and Linux, after `sudo -v` there if prompts are forbidden or it runs with `--json`. |

## Running sessions

[Troubleshooting sessions](https://docs.unity.com/en-us/transform-cli/troubleshooting-sessions.md)

| Error text | Action |
|---|---|
| `No session with id or name '<id>'`, `Session <id> is no longer running: …`, or `TRANSFORM_SESSION names '<id>', which is not running` (`SESSION_NOT_FOUND`) | If its host exited, read `session logs --session <id> --all` for why. If you created it, create it again and re-import the source; otherwise tell the user. Don't switch to one of `data.candidates`, because they may belong to other jobs. |
| `<n> sessions are named '<name>'` (`AMBIGUOUS_SESSION`) | Pass the id of yours from `data.candidates`. |
| `~/.transform/sessions.json can't be read` (`SESSION_REGISTRY_INVALID`, exit 1) | Tell the user: the file has to be fixed or moved aside by hand, and the hosts it listed stopped by hand. No command rewrites it. |
| `option '--session <id>' argument missing` (`INVALID_COMMAND_ARGS`) | An option's value started with `--`, often an empty variable (`--session $S --json`). Pass the value; one that starts with `--` goes as `--name=--value`. |
| `'session close --all' asks before it changes anything, and can't ask here` (`INVALID_COMMAND_ARGS`) | It closes other jobs' sessions too. Close only the sessions you opened, by `--session <id>`; `--all --dry-run` lists them, and `--all --yes` is only for when the user asks for every session closed. |
| `Using session <id>.` on stderr | The command used the active session because none was named. Pass `--session <id>`. |
| `session list` shows `busy` with no command | The host is alive but didn't answer `info` within 1.5 s: treat it as busy, not dead. Run `session list` again; if it stays that way, read `session logs --session <id> --follow`. |
| `session list` shows `busy: <group> <command> <time>` | That command has not returned, which doesn't prove progress. Watch `session logs --session <id> --follow`. Close it only if you started it and it has clearly hung: `session close --session <id>` discards the scene, which can't be exported first. Then start over. |
| `… answered with something that isn't valid JSON …; the command ran nonetheless` (`INTERNAL_ERROR`, exit 1) | The command did run, so the scene may have changed. Check with `scene info` or `occurrence info` before retrying; don't repeat a command that changes the scene blindly. Report it with `session logs --session <id> --all`. |
| `session list` shows `unreachable` | Read `session logs --session <id> --all`. If you started it, `session close --session <id>` stops it even though it doesn't answer. |
| `session close` warns `Process <pid> in <id>'s entry is still running, but it can't be confirmed as the session's host …` | The session is dropped from the list and the process left running. Tell the user rather than kill a process you didn't start. |
| A session vanished from `session list` | Its host died. Read that session's log for why, then recreate it. |

## The UI and rendering

[Troubleshooting the UI and GPU rendering](https://docs.unity.com/en-us/transform-cli/troubleshooting-ui.md). In each case the session is fine: keep working headless.

| Error text | Action |
|---|---|
| `Could not open the UI for <id>; it is still running headless.` (`UI_ATTACH_FAILED`, exit 6) | Read `uiError` from `session info --session <id> --json` and tell the user the fix it names: `session new --pxzui <folder>` for a UI elsewhere, a desktop session or X forwarding for no display, write access to the SDK folder. |
| `The only Vulkan device here renders on the CPU (...), and a window on one can crash the session, so none is opened.` | Screenshots still work, slowly. To look at the scene, use a machine with a GPU, or from WSL the Windows build (`transform.exe`, which takes `/mnt/c/...` paths). |
| `This machine has an integrated and a discrete GPU (...), and a window crashes the session unless Windows runs it on the discrete one, so none is opened.` | For a window, tell the user to set the `python.exe` the message names to High performance in Settings > System > Display > Graphics, then start a new session. |
| `The Asset Transformer SDK <version> for macOS has a bug that crashes the session as it builds a window, so none is opened.` | Don't retry `ui open`. To look at the scene, tell the user to use a later macOS SDK release once one exists, or Windows or Linux. |
| The UI is a menu bar over a black viewport | Run `ui close` then `ui open`. If it persists, tell the user to close the UI and delete `%APPDATA%\PixyzSDK\PixyzUI_v<version>.ini` (Windows) or `~/PixyzSDK/PixyzUI_v<version>.ini` (macOS, Linux). |
| `This operation renders, and no OpenGL context could be created here` (`NO_GPU`) | Skip the screenshot and `algo remove-occluded`; everything else works. On Linux, Mesa's software renderers let them render on the CPU, at 30 to 60 s a screenshot: suggest it to the user. Don't call `view` functions from `run code` / `run file` there, because they can end the session. |

## Scripts and the scene

[Undo and scripts](https://docs.unity.com/en-us/transform-cli/undo-and-scripts.md)

| Error text | Action |
|---|---|
| `The import of <file> added no geometry, only empty occurrences …` (`COMMAND_FAILED`, exit 6) | The file is empty or damaged; the scene is left as it was. Check the file, or export it again from its source; don't retry it unchanged. |
| `The export also removed <n> line(s) (curves) from the session's scene …` (warning) | The `.pdf` / `.prc` writer deletes the lines it writes from the live scene, with no undo. Export every other format first, or re-open the model (`scene open` / `scene import --clear`) after. |
| `This SDK doesn't import '<ext>' files. 'scene formats --import' lists the formats it reads.` (`INVALID_COMMAND_ARGS`, exit 2) | No flag changes what a build imports. Run `scene formats --import --session <id> --json` and tell the user which formats this SDK reads. |
| None: a command succeeds and `scene info` counts don't change | Some algorithms change nothing until the scene is prepared, such as `filletMesh` until lines of interest are marked (`identifySharpEdges` or `identifyLinesOfInterest`). Read the call with `sdk api`, run the step it needs first, and compare the counts again. |
| `Exception: SystemExit: <message> (exit code 2)` (`SCRIPT_FAILED`) | The script's `argparse` refused the arguments after `--`. Fix them; `-- --help` prints the script's own usage. The session is fine. |
| `Exception: NameError: name '<word>' is not defined` or `SyntaxError` (`SCRIPT_FAILED`) from `run code` in Windows PowerShell, on a word that was in double quotes | Windows PowerShell drops every `"` from an argument. Send the code on stdin: run `$OutputEncoding = [System.Text.UTF8Encoding]::new()`, then pipe a here-string (`@'` ... `'@`) to `unity transform run code - --session <id> --json`. Don't write a file for it. |

## Removed spellings

Older builds took these spellings, and examples you've seen may still use them. This build refuses each with `INVALID_COMMAND_ARGS` (exit 2), except `--session .`, which fails with `SESSION_NOT_FOUND` (exit 6) because `.` is read as a session's name. Use the spelling on the right.

| Removed | Use instead |
|---|---|
| `run info`, `run import`, `run tessellate` and the other `run <verb>` commands | The `scene`, `algo` and `material` commands |
| `sdk help` | `sdk guide` |
| `algo optimize` | `workflow run optimize`, or `algo decimate` then `algo remove-occluded` with values for the model at hand |
| `sdk install <name> --path <dir>` | `sdk install --path <dir> --name <name>` |
| `sdk install --into <dir>` | `sdk install --output-dir <dir>` |
| `--session .` | `--isolated` |
| A session id without `--session` | `--session <id>` |
| `session ui-open`, `session ui-close` | `ui open`, `ui close` |
| `viewer open`, `viewer close`, `session new --viewer` | `ui open`, `ui close`, `session new --ui` |
