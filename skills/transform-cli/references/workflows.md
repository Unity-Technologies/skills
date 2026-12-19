# Workflows

Relative paths in this file resolve to the skill directory, the folder above `references/`.

A workflow is a recipe of several steps, kept as a Python file, that runs on a session's scene. Each step that changes the scene is one undo step (one that changes nothing adds none), and every step reports the scene's polygon and triangle counts before and after. A step that raises stops the run and is named, with the results of the steps before it. It is not rolled back: if it changed the scene before it raised, its `undoSteps` in `data.steps` is `1` and `scene undo` reverts it; if it is `0`, the step changed nothing, so don't undo, because that reverts the step before it. Run `unity transform workflow --help` for the commands this build has, and `unity transform workflow show <name> --json` for one workflow's parameters, types and defaults. The docs explain workflows in full: [Workflows](https://docs.unity.com/en-us/transform-cli/workflows.md) lists the pages.

## Contents

- [Built-in workflows](#built-in-workflows)
- [Sample workflows](#sample-workflows)
- [Capturing a session](#capturing-a-session)
- [Where workflows come from](#where-workflows-come-from)
- [Installing a shared workflow](#installing-a-shared-workflow)
- [Writing one](#writing-one)
- [When the SDK changes](#when-the-sdk-changes)
- [Outside the CLI](#outside-the-cli)

## Built-in workflows

[Built-in workflows reference](https://docs.unity.com/en-us/transform-cli/workflows-builtin.md) gives every parameter.

| Workflow | Does |
|---|---|
| `optimize` | Repairs and tessellates, then, while the scene is over budget, deletes duplicated parts, small parts and hidden geometry, and decimates to the budget; generates UVs and tangents. |
| `glb-preview` | A lightweight GLB for a web preview: repairs and tessellates CAD, merges by material, compresses geometry and textures, decimates, and exports. |
| `realtime-budget` | Brings an assembly to a triangle budget, sharing it between part groups by visual weight. `--param triangles=<n>` sets the budget, and `--param "groups=Body=2,Seat=0.5"` weighs parts by name pattern. |
| `generate-uv` | UVs on one channel, projected, packed and fitted to 0-1. `--param projection=aabb\|cubic-aabb\|mbb\|cylinder\|sphere` picks the shape, and `occurrence=<id>` limits it to one occurrence. `algo generate-uv` is now `workflow run generate-uv`. |
| `lods` | Levels of detail: a decimated copy of the source per ratio (`--param ratios=50,25,12.5`, the default, at most 8), beside it; the source is unchanged. The source is `--param occurrence=<id>`, else the scene's one top-level occurrence: a scene with several fails (exit 6), so pass the part or group the parts under one occurrence first (`occurrence create`, `occurrence set-parent`). `data.output` has a line per level with its triangle count and occurrence id, for `scene export --occurrence <id>`. A source with no triangles fails: `algo tessellate` first. A level that kept no triangles fails the run after the levels are made: `scene undo` removes them, then retry with larger ratios. |

Steps that render are skipped with a warning on a machine without a GPU, and a workflow that declares `gpu = "required"` is refused with `NO_GPU` before any step runs. A run that leaves no triangles, whose steps had none to work on (CAD such as STEP is surfaces until tessellated: `algo tessellate` first, or `--param tessellate=true` on `realtime-budget`), or whose `--output` mesh file holds none still exits 0, with a warning in `warnings`: check it before using the result.

`workflow run <name> --input <file> --output <file>` imports the file into an emptied scene first (as `scene import --clear`) and exports after the last step. Without `--input` it runs on the session's scene; on an empty scene it fails with `WORKFLOW_EMPTY_SCENE` (exit 4): pass `--input`, or `scene import` first. `workflow show`, `run`, `check` and `emit` take the path to a workflow file as well as a name. `run file` refuses a workflow file (exit 2) and names `workflow run <path>` instead. [Run a workflow](https://docs.unity.com/en-us/transform-cli/workflows-run.md)

## Sample workflows

A workflow whose `origin` is `sample` ships with the CLI, so it needs no agreement from the user to run. It is an example of one technique, written for the SDK versions its `requires-sdk` names. [Built-in workflows reference](https://docs.unity.com/en-us/transform-cli/workflows-builtin.md) says how samples differ from built-ins.

- Run `unity transform workflow check <name> --session <job> --json` first. `unsupported` means the loaded SDK is outside the sample's `requires-sdk`: don't run it.
- If its parameters cover the job, run it as it is with `--param`.
- If a step must change, offer to copy it with `unity transform workflow copy <name> --as <new-name>`, and write the copy only when the user agrees, because it lands in their `~/.transform` or project. The copy's `origin` is `user` or `project`.
- Tell the user the result came from a sample, and which one.

## Capturing a session

`unity transform workflow capture <name> [--session <id>] [--project] [--force]` writes what the session did to its scene as a workflow (`~/.transform/workflows/<name>.py`, or the project's with `--project`). When you assembled several steps that worked and the user is likely to repeat the job, offer to capture them (or to write one with `workflow new` or `workflow copy`), because `workflow check` then keeps them working across SDK releases. Write it only when the user agrees, because it lands in their `~/.transform` or project.

- The first `scene import` and every `scene export` become no step: the model comes from `--input`. Read-only, failed, undone and no-change commands are left out (`data.skipped`, each with its `reason`), and `scene clear`, `session reset`, `scene open` or `scene import --clear` starts the capture over. [Workflow file reference](https://docs.unity.com/en-us/transform-cli/workflows-reference.md) has the full table.
- A step that names an occurrence id from the session finds it on replay by its path (the names from the model's top occurrence down, as they were when the command ran, so the file name doesn't matter), because each new import gives other ids. Same-named siblings, a duplicate and its original among them, are told apart by their order, with a warning. With no occurrence at that path, or one it can't tell apart, the step fails and changes nothing. A session started by an older CLI records no paths: then `warnings` names those ids, which match only the scene captured from, so rewrite those steps to find parts by name before replaying on a new import.
- The header sets `requires-sdk` to the session's SDK version, so an older SDK refuses the captured workflow with `SDK_UNSUPPORTED` (exit 4). Nothing to capture fails with `COMMAND_FAILED` (exit 6); a name already taken, with `INVALID_COMMAND_ARGS` (exit 2) without `--force`.

## Where workflows come from

A name found in more than one place runs the first:

1. Project: `.transform/workflows/` in the current folder.
2. User: `~/.transform/workflows/`.
3. Built-in and sample: `workflows/` beside the CLI.

`workflow list --json` and `workflow show <name> --json` give each workflow's `origin` (`project`, `user`, `built-in` or `sample`) and `path`, and `shadows` the files of the same name it hides. A project or user workflow is Python that runs with the user's permissions, and a project's can come with a repository someone else wrote, so before running one the user didn't name, show them its `path` and run it only once they agree. To use the built-in it hides instead, pass the built-in's `path` from `shadows` to `workflow show`, `check` and `run` in place of the name, because the name still resolves to the project's or user's file.

A file that can't be read still holds its name: `workflow list` shows it as `invalid`, and every command refuses it with `WORKFLOW_INVALID` rather than run a lower one in its place. `workflow new`, `copy` and `install` warn when the file they write hides a built-in of the same name; tell the user, because the built-in no longer runs under that name.

## Installing a shared workflow

`unity transform workflow install <file-or-url> [--sha256 <hash>] [--project] [--force] --json` installs one workflow file a team shares, from an `https://` URL or a path, into `~/.transform/workflows/` (or the project's with `--project`). [Install a shared workflow](https://docs.unity.com/en-us/transform-cli/workflows-install.md) gives its results and errors.

- A workflow file is Python that runs with the user's own permissions, so install one only from a URL or path the user gave you, and pass `--sha256` when they have the file's hash, because it pins the exact file. Don't look for a workflow online to install.
- A file edited since it was installed, or one the CLI didn't install, fails with `INVALID_COMMAND_ARGS` (exit 2). Don't pass `--force` unless the user agrees to lose that file.
- Run `workflow check <name>` before running one: an installed workflow is unchecked. The check covers only `pxz` calls, and a workflow can import only the standard library, `pxz` and the packages of the session's Python runtime, such as `numpy`, so one importing another module passes the check and fails when it runs.

## Writing one

`workflow new <name>` writes a template, and `workflow copy <name> --as <new>` copies a workflow to change it (`--project` puts either in the project). The header is TOML in comments (`description`, `requires-sdk`, `requires-cli`, `gpu`, and a `[params.<name>]` table per parameter with `type`, `default`, `help`, and optionally `choices`, `min`, `max`). Steps are functions marked `@step("<name>")` that take the parameters as `p` and run in file order; `when=lambda p: …` skips a step, and `gpu=True` skips one on a machine that can't render. Each run starts after `from pxz import *` in a fresh namespace, with `SDK_VERSION`, `sdk_at_least("<version>")` and `tx`, the code behind the CLI's own commands. `print` goes to the session log and the result's `output`. [Write a workflow](https://docs.unity.com/en-us/transform-cli/workflows-write.md) and [Workflow file reference](https://docs.unity.com/en-us/transform-cli/workflows-reference.md) have the rest.

| `tx` function | Does |
|---|---|
| `tx.counts(occ=None)` | `(polygons, triangles)` under `occ`, or the whole scene; hidden geometry included |
| `tx.polygons(occs, triangles=False)` | The polygon count under `occs`, or the triangle count with `triangles=True` |
| `tx.diagonal(occ=None)` | The bounding box diagonal in mm, under `occ` or the whole scene |
| `tx.remove_occluded(occ, level="polygons", resolution=1024, sphere_count=16, fov=90, adjacency_depth=1, transparent_as_opaque=False, hemisphere=False)` | As `algo remove-occluded`; `level` is `parts`, `patches` or `polygons`. Renders, so needs a GPU |
| `tx.decimate_to_tolerance(occ, tolerance)` | As `algo decimate --tolerance` |
| `tx.decimate_target(occs, strategy, ...)` | As `algo decimate --ratio` / `--triangles`, with `algo.decimateTarget`'s remaining arguments, positional. Use it rather than `algo.decimateTarget`, whose leftover patches make a later UV, normals or repair step fail |
| `tx.check_uv_packing(occs, resolution)` | Raises, before the step changes anything, when packing the UVs needs more memory than the machine can spare |
| `tx.warn(message)` | Adds `message` to the run's `warnings`. A session an older CLI started hasn't got it: `getattr(tx, "warn", print)(message)` in a shared file |

## When the SDK changes

`workflow check <name> --session <id> --json` binds every `pxz` call against the session's SDK. A broken workflow fails with `WORKFLOW_BROKEN` (exit 6), and each problem in `data.results[].problems` gives its line, the call, what is wrong and the signature the SDK has now. Fix each call to that signature, unless the workflow must keep working on older SDKs too. After a new SDK is installed, run `workflow check --all` in a session on it. [Update a workflow for a new SDK](https://docs.unity.com/en-us/transform-cli/workflows-check.md)

To keep one workflow working on several SDK releases:

- **One call:** branch inside the step with `if sdk_at_least("<version>"): … else: …`. `workflow check` skips the branch the session's SDK won't take.
- **A whole file:** add a variant `<name>@<version>.py` next to the base file. A session runs the newest variant its SDK has reached, else the base file.
- **A floor:** `requires-sdk = ">=<version>"` refuses an older SDK up front with `SDK_UNSUPPORTED` (exit 4).

A session started by a CLI from before workflows existed can't run or check one, and one from before `workflow capture` has no journal to capture (`SESSION_OUTDATED`, exit 4): start a new session.

## Outside the CLI

`unity transform workflow emit <name> --output <script>.py [--param <name=value>]` writes a standalone Python script that runs with plain `pxz` and no session: `python <script>.py --input <file> --output <file> [--<param> <value> ...]`, each parameter a kebab-case flag, and `--help` lists them. It exits 0 when done, 1 when the run fails, 2 on bad arguments. In a session, run it with `unity transform run file <script>.py -- --input <file> --output <file>`, with absolute paths. Use `--output` rather than redirecting with `>`, because Windows PowerShell 5.1's `>` writes UTF-16, which Python can't run. [Run a workflow outside the Transform CLI](https://docs.unity.com/en-us/transform-cli/workflows-emit.md)
