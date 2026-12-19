# Sessions

Relative paths in this file resolve to the skill directory, the folder above `references/`.

A session is a detached host that owns one scene and outlives the CLI call that made it. Run `unity transform session --help` for the commands this build has. The docs explain sessions in full: [Sessions](https://docs.unity.com/en-us/transform-cli/sessions.md), and [Troubleshooting sessions](https://docs.unity.com/en-us/transform-cli/troubleshooting-sessions.md) for each failure.

A session's name (`session new --name`) uses letters, digits, `.`, `_` and `-`, can't start with `ses_`, and must be unique among running sessions: `session new` refuses a taken name with `INVALID_COMMAND_ARGS` (exit 2). Every command that takes a session accepts the id or the name.

## Which session a command uses

1. `--session <id>`, when given.
2. Else the session `TRANSFORM_SESSION` names. A session it names that isn't running is `SESSION_NOT_FOUND`, never a fallback to the active one.
3. Else the active session: the one `session new` last started, or the one `session use <id>` picked. When it closes or its host dies, another becomes active (with a warning in `warnings` for a dead host), so check `data.sessionId` against the session you expect.
4. Else `NO_SESSION` (exit 4).

A session that `--session` names and isn't running is `SESSION_NOT_FOUND` (exit 6); `session logs --session <id> --all` still reads its log. Every result names the session it used in `data.sessionId`.

## Who creates and closes sessions

| Command | Creates a session | Closes it |
|---|---|---|
| `session new` | Yes, and makes it active unless `TRANSFORM_SESSION` is set | No |
| `run file` / `run code` without `--session` | Only with `--isolated`, or when no session is running at all and `TRANSFORM_SESSION` is unset | Only the one it created |
| `run file` / `run code` with `--session` | No | No |
| Every other command | No: it needs a running session | No |
| `session close --session <id>` | No | That session |

An isolated session is never active, so a loop of `run file … --isolated` over many files can't mix scenes or leave hosts behind. `--isolated` with `--session` is refused (exit 2). One run that loops over several files shares one scene, so clear it between files or run once per file.

## Agents side by side

The active session is shared by every process of the same user, so it can change under an agent that relies on it. Launch each agent with `TRANSFORM_SESSION=<name>` in its environment, or pass `--session <id>` on every call. While `TRANSFORM_SESSION` is set, `session new` leaves the active session as it is. `~/.transform/.env` doesn't set it, because every process shares that file.

A session runs one command at a time; a command sent while another runs queues behind it, waits as long as that one runs, and says so on stderr. Only `ui open`, `ui close` and `sdk guide` bound the wait, to 10 s, and `scene screenshot`, to 10 minutes with its render: their stderr line says so, and one still queued then fails with `BRIDGE_TIMEOUT` naming the busy command (`data.busy`), without running. `session list` shows such a session as `busy`, with the command it runs and for how long (`running` in `--json`). `busy` means a command has not returned, not that it is making progress: a hung script stays `busy`. `session close` stops a session still busy after about 5 seconds (`data.terminated: true`), and closing discards the scene, the running command and the queue, so a busy session can't export first. So if your own session shows `busy`, watch `session logs --session <id> --follow`, and close it only once it has clearly hung. Leave a busy session you don't own alone.

## Where a session runs

A session runs in `~/.transform`, so a relative path inside a script (`pxz.io.importScene("model.step")`) resolves there. Write absolute paths in `pxz` calls. A path given to a command, such as `scene import .\model.step` or `run file .\fix.py`, resolves where you run the command. A script's own arguments go after `--` and reach it as typed, so pass absolute paths there too, and put every CLI option, `--json` included, before the `--` (`run file x.py --session <job> --json -- --input C:\in\a.step`), because everything after it is the script's `sys.argv[1:]`. An `argparse` script runs unchanged; [Undo and scripts](https://docs.unity.com/en-us/transform-cli/undo-and-scripts.md) says how a session runs a script.

## Starting over and keeping a scene

- To try something again on the same model, such as another decimate ratio, run `scene undo --to "scene import"` instead of resetting, because it keeps the import and importing a large file again is slow (the Undo section of scene-editing.md).
- To start over on a new model in the same session, run `session reset`, because it clears the scene, its materials and the script variables. Run `scene clear` instead only when a later script needs variables an earlier one set, because it deletes the occurrences and resets the scene root, and keeps the materials and the script variables.
- To keep the scene past `session close`, save it with `scene export <file.pxz>` (always the whole scene: `--occurrence` is refused for `.pxz`) and load it later with `scene open <file.pxz>`. Warn the user before `scene open`, because it replaces the whole scene and clears the undo history, even when the file fails to open.

## The UI

`ui open` builds the SDK's interactive UI, a real window on the session's scene, and costs about 450 MB; `ui close` destroys it. `session new --ui` opens it at startup. Whoever is at the UI can edit the scene and run operations in it, and the session's commands see those changes. `session list` and `session info` report the session's `mode` as `headless` or `ui`. A session starts headless and needs no GPU or display; `scene screenshot` renders offscreen.

- Don't open the UI just to take a screenshot, because `scene screenshot` renders offscreen.
- While the UI is open, run `scene info` again before relying on an earlier reading, because the user can edit the scene and run operations in it.
- If `ui open` fails with `UI_ATTACH_FAILED`, read `uiError` from `session info` and keep working headless without respawning or retrying, because a failed attach leaves the session fully usable. Tell the user the fix the message names. It refuses on purpose where a window crashed the session host: a CPU-only Vulkan renderer (`llvmpipe`, as in WSL), a Windows laptop whose session `python.exe` isn't set to High performance, and macOS with SDK 2026.6 or earlier ([Troubleshooting the UI and GPU rendering](https://docs.unity.com/en-us/transform-cli/troubleshooting-ui.md)).
- A registered SDK whose `pxzui` the session can't find takes `session new --pxzui <folder holding pxzui>`; a read-only SDK folder breaks only `ui open`, never the session's start.
- On a CPU-only renderer, screenshots still work but take up to a minute (`session info` reports `softwareRenderer`), so don't treat a slow screenshot as a hang.
- If the user refers to "these parts" or "what I picked" in the UI, run `selection get` for their ids. Use `selection set <id...>` to show the user parts you found.
