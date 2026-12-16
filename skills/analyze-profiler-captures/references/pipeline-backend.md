# Pipeline backend

This file is the only backend-specific part of the skill: it maps each operation to a `com.unity.pipeline` command.

## Contents

- Operations
- Errors
- Recording a capture
- Choosing a target
- Player capture
- GPU workflow
- Launching an Editor
- Result quirks
- Full documentation

## Operations

Run each as `unity command diagnostics <command> [arguments]`. For a large result, pass `--format json` and redirect it to a file outside the project, then parse that file, because the default table output can be truncated. Every analysis command except `profiler_session` takes `--session <sessionId>`. The recording commands (`profiler_targets`, `profiler_connect`, `profiler_record`, `profiler_record_status`) do not.

| Operation | Command | Key arguments | Fields read |
|---|---|---|---|
| open a session | `profiler_session --capture <path> --confirm true` | `--capture` (absolute, or relative to the project root), `--confirm` (required to load), `--dry-run` (preview what would be replaced) | `sessionId`, `frameRange`, `threads` |
| close | `profiler_close --session <id>\|all` | `--session` | `closed` |
| summarize and rank frames | `profiler_summary --sort cpu\|gc\|gpu\|main\|render` | `--first-frame`, `--last-frame`, `--spikes`, `--sort`, `--hiccup-factor` | `spikes`, `cpuFrameMs.median`, `bottleneck`, `hiccup`, `gpuFrameMs` |
| break down a frame | `profiler_frame --frame <n> --exclude <names>` | `--frame` (default: the slowest), `--thread`, `--exclude`, `--limit` | `hotPaths`, `hotLeaf`, `topSelf`, `topGc`, `description` |
| aggregate markers | `profiler_markers --thread <name>\|all --sort self\|gc --exclude <names>` | `--thread` (default `Main Thread`), `--sort`, `--exclude`, `--filter`, `--first-frame`, `--last-frame` | `selfPercent`, `heaviest`, `heaviestGc`, `description` |
| read a sample | `profiler_sample --frame <n> --thread <name> --sample-id <id>\|--marker <path> --max-children <n>` | `--frame`, `--thread`, `--sample-id` or `--marker`, `--max-children` | `percentOfThread`, `percentOfParent`, `children`, `objects`, `objectCount`, `objectsFrom` |
| GPU markers | `profiler_markers --domain gpu --sort self\|total --exclude <names>` | `--domain`, `--sort`, `--exclude`, `--filter`, `--first-frame`, `--last-frame`, `--limit` | `selfPercent`, `heaviest`, `gpuSelfMs`, `gpuTotalMs` |
| GPU hot path | `profiler_frame --domain gpu --frame <n>` | `--domain`, `--frame` | `hotPaths`, `hotLeaf` |
| counters | `profiler_counters [--counters]` | `--counters` (comma-separated names; omit to list them) | counter names, statistics |
| read with callstacks | `profiler_sample --callstacks true` | `--callstacks` | `allocations`, `callstack`, `callstackNote` |
| list recording targets | `profiler_targets` | none | the Editor and connected development Players |
| point the Profiler at a target | `profiler_connect --target editor` | `--target` | connection status |
| start a recording | `profiler_record --frames <n>` | `--frames`, `--areas CPU,GPU`, `--callstacks GCAlloc` | recording started |
| check a recording | `profiler_record_status` | none | `status`, `path` |
| stop a stalled recording | `profiler_record_stop` | none | final `status`, `path` |
| overlapping samples | `profiler_sample --related-thread` | `--related-thread` (needs `--marker` or `--sample-id`) | `related` |

Notes:

- `--exclude` takes comma-separated marker names, for example `WaitForTargetFPS,WaitForLastPresentation,Gfx.WaitForPresentOnGfxThread` (present and frame-pacing waits). `Idle`, `Semaphore.WaitForSignal` and `GC.Alloc` are always left out.
- A marker path for the Editor's main thread starts at `EditorLoop` (and `PlayerLoop` in Play mode).
- Summary, frame, markers and counters analyze the capture's second frame onward by default, because the first frame is usually partial; an info-level log line on stderr says so. Pass `--first-frame` to include it.
- A command that cannot answer exits non-zero and writes no result. See "Errors".
- `profiler_markers` writes one record per marker; every other command writes one object.
- A long run on a large capture can pass the CLI's default timeout: pass `--timeout <seconds>`, or `--detach` and poll the job.
- CPU marker records give `selfMs` and `totalMs` as `{ sum, mean, median, min, max, perAnalyzedFrame }`. GPU marker records give `gpuSelfMs` and `gpuTotalMs` as `{ sum, mean, median, max, maxFrame }`, over only the frames the marker appears in (`framesPresent`), so a GPU `mean` is not a per-frame average of the range.
- GPU marker aggregation reads one view per frame per thread, so a range over 300 frames is slow: narrow `--first-frame`/`--last-frame` or set `--thread`.

## Errors

The error code and the reason are on stderr, including under `json` or `ndjson`, and stdout is empty. The exit status only signals failure; the error code names the cause.

| Error code | Root cause | Resolution |
|---|---|---|
| `NotFound` | Unknown session, file, frame, thread, marker or sample | Check the id or path. For a missing marker path segment, pick from the child names the error lists |
| `InvalidUsage` | Unknown `--sort`, or a load without `--confirm` | Fix the argument. Pass `--confirm true` after the user accepts the warning |
| `Failed` | A recording or memory snapshot owns the Profiler | Wait for it to finish, then run again |
| `Failed` | The Profiler history changed during the run | Run the command again |
| `EDITOR_NOT_RUNNING` | The Editor exited during a recording (`profiler_record_status` reports it as final) | Relaunch the Editor and record again |
| `Failed` | Anything else | Read the message and the command reference, then retry |

## Recording a capture

1. Connect to the target chosen in "Choosing a target": `profiler_connect --target editor` for the Editor, or `--target=<guid>` from `profiler_targets` for a development Player (build and launch it as in "Player capture").
2. `profiler_record --frames 300` starts recording and returns at once. For any GPU question, enable the GPU area explicitly with `--areas CPU,GPU`. The GPU Usage module is off by default, and a capture recorded without it has no GPU time. `--areas` turns the listed modules on only for this recording, so the Profiler window shows GPU off again afterwards; that is expected. List CPU too, to keep the CPU samples (`--areas` is a comma-separated string, not JSON). For a physics question add `Physics` for 3D physics or `Physics2D` for 2D physics. Record without `--callstacks` for timing questions, because GC call stacks add `Profiler.Callstack` samples that inflate the CPU time of allocating frames and can look like a hiccup. Add `--callstacks GCAlloc` only for a GC question, and when reading timing from such a capture, exclude `Profiler.Callstack` and check a spike is not made of it.
3. Poll `profiler_record_status` until `status` is `completed`, then read `path`. Poll in separate calls about 5 seconds apart, not one long foreground loop, because a long loop can hit the shell tool's timeout. Without `--output-path`, captures go to the Profiler's capture folder, or `ProfilerCaptures/` in the project root when none is set; list that folder for earlier captures before recording. If `status` is `failed` or `interrupted` (a domain reload, such as a script change, ended it), the recording was ended and nothing was saved (`unreadable` can appear briefly while the status file is written: poll again, and treat it as stalled if it lasts past the twice-the-duration limit below): restore any Play mode or auto-tick change, tell the user why (see below), and record again. If `framesRecorded` is still 0 after about 30 seconds while the target is running, treat it as a 0-frame recording and recover as step 4 of "Player capture" describes. If frames are recorded but it is still running after twice the time they should take, treat that as a stalled recording, not an ended one: run `profiler_record_stop`, which stops it, saves the frames recorded so far and returns the final status. Left alone, `profiler_record` stops and saves on its own after `--timeout-seconds` (default 300). Wait for a terminal `status`, and only then restore state and record again. If `profiler_record_stop` is not listed by `unity command diagnostics`, tell the user and stop.

Entering Play mode or changing a script during a recording ends it, and nothing is saved. Enter Play mode first, then record. Recording the Editor in Edit mode only advances frames while the Editor ticks, so keep `editor set_auto_tick` enabled. If the `profiler_record` notes in the command reference say it turns auto-tick on for the recording and restores it, skip the manual auto-tick steps in this file, so the two don't fight over the restore. Ask the user before changing either. Pass `--persist false` when enabling auto-tick for a recording, because the default persists the choice for the rest of the Editor session. Restore the previous Play mode after the recording completes. No command reads the auto-tick state, so unless you know what it was, tell the user you turned it on and ask whether to leave it on.

## Choosing a target

1. Follow the user's explicit choice of Editor Play mode or Player.
2. Otherwise run `profiler_targets`. A connected development Player is a candidate only, because it can be from another project or a stale connection. Its `name` shows the platform and host (for example `WindowsPlayer(2,HOSTNAME)`), not the product or project, so check those match the user's setup. When you can't tell whose Player it is, ask the user, or make sure the only Player running is the one you launched.
3. Choose a Player for runtime or GPU questions, and Editor Play mode for Editor or tool performance, because the Editor adds its own cost to a game.
4. When the request does not say, ask the user.

## Player capture

An Editor Play-mode capture is a poor proxy for runtime GPU cost: the Editor draws its own windows (nearly all GPU time can land under `GUIView.DoPaint`). Use a Player when "Choosing a target" picks one.

Ask the user before building or launching, because a build takes minutes and writes into the project. Build to a folder outside the project, and note the active build target first, because the build can switch it and trigger a re-import. Build and launch with the project's current Graphics APIs settings and never force a graphics API, because the API is the user's choice: if they want another one, they change it and you build again.

1. Build a development Player with Autoconnect Profiler on through the Editor's Pipeline command, `unity command build run`, not `unity build`, which starts a separate batch Editor. For example `unity command build run --output-path <path outside the project> --options '["Development","ConnectWithProfiler"]' --confirm true`. For a Windows Player, `--output-path` is the Player's `.exe` path. Pass `--scenes` as a JSON array of scene asset paths, for example `--scenes '["Assets/Scenes/Main.unity"]'`, to build only the scene in question, and run with `--dry-run true` first to check the target and scenes. `--options` takes a JSON array, not a comma string. Poll `build status` until it is `completed`.
2. Keep one Player running, because a second one competes for the Profiler connection: if one from an earlier launch is still running, ask the user to close it first. Launch, connect and stop by platform:
   - Desktop (Windows, macOS, Linux): `build run` only builds, so start the built executable. To stop it, ask the user to close it.
   - Android: `build run` only builds and rejects `AutoRunPlayer`. Once the user approves, install with `adb install -r <apk>` and launch with `adb shell monkey -p <package> -c android.intent.category.LAUNCHER 1`. The Profiler connects over USB or the network. To stop it, ask the user, or run `adb shell am force-stop <package>` once they approve.
   - iOS: the build writes an Xcode project. Ask the user to run it on the device from Xcode and to stop it there.
   - Consoles: follow the platform's documentation.
3. Run `profiler_targets` after every launch, because the Player's id changes each time, then `profiler_connect --target=<guid>` for the Player. Use the `=` form or the target name, because an id can be negative and would otherwise be read as a flag.
4. If the command reference says `profiler_record` manages auto-tick, never toggle it yourself and skip the auto-tick parts of this step and step 5. Otherwise ask the user before enabling auto-tick, then run `editor set_auto_tick --enabled true --persist false` immediately before `profiler_record`, because the setting may not survive a connect or a Player relaunch. The first recording after a launch can stay at 0 frames and end with "No Profiler frames were recorded", because ticking was off or the Player is not connected yet. Recover once: check `profiler_targets` shows the Player as connected, enable auto-tick again if you manage it, run `profiler_connect` for the Player explicitly, and record again. If it still records 0 frames, stop and tell the user, and ask whether to leave auto-tick on. After a relaunch, `current` in `profiler_targets` can point at the new Player while no data flows: connect again explicitly.
5. When the recording completes, if you enabled auto-tick, tell the user it is on and ask whether to leave it on (unless you know its earlier state, then restore it). Then ask the user to close or stop the Player as in step 2, because ending its process from here may be blocked.

## GPU workflow

1. Record with the GPU area enabled explicitly: `--areas CPU,GPU` (see "Recording a capture"). Confirm it before analyzing: `areas` in `profiler_record_status` lists `GPU`, and `profiler_summary` reports `gpuFrames.withData` above 0. Without GPU samples the GPU question cannot be answered, so record again with the GPU area enabled.
2. Run `profiler_markers --domain gpu` first, then `profiler_frame --domain gpu` on a typical frame.
3. The GPU frame time is `gpuFrameMs` from `profiler_summary` (the GPU Frame Time counter). When it is missing or 0 for most frames, use the outermost GPU marker's `gpuTotalMs.median` instead and say so in the report; the outermost marker is the one with the largest `gpuTotalMs.sum`, usually the render loop or camera marker. The median ignores frames with missing or partial GPU data, while dividing a sum by the range's frame count can flip the GPU-bound call. Cross-check against the sum of the GPU markers' self time for the same frames (`--first-frame` and `--last-frame` set to them) and report any mismatch; the sum is never the GPU frame time itself. Report the outermost marker's `framesPresent` against the range's frame count as the number of frames with GPU data.
4. Check the GPU data is trustworthy before concluding:
   - GPU time larger than the frame time (the GPU frame time above the frame time of the same frames, or any single GPU sample's self time above its frame time; do not compare it with `cpuFrameMs.median` of a range that includes frames without GPU data) means the GPU data is invalid: the GPU-bound call is "cannot determine", with the values; compare pass shares only with caution and suggest the platform's GPU frame capture tool.
   - Frames with no GPU samples are missing data, not idle GPU time. They pull the minimum to 0 and the mean down, so leave them out of averages and report how many there were.
   - CPU worker threads with render work (for example `Render.Mesh` or `ParticleSystem.Draw` samples) but no GPU samples mean the GPU attribution is incomplete: say so and name the Editor version. Name the graphics API only when the user stated it, because the skill does not detect it.
   - Render pipeline pass markers can be missing, leaving GPU time only on native markers such as `RenderLoop.ScheduleDraw` and `Render.Mesh`, so per-pass attribution is not possible: say so. In a 6000.6 or later Editor (check `m_EditorVersion`), a Player built with the Release managed code variant has no C# profiler markers even as a Development Build. On a RenderGraph pipeline (HDRP, or URP outside Compatibility Mode), a missing `ExecuteRenderGraph` marker points to that cause; Built-in and URP Compatibility Mode never emit it. Check `managedCodeVariant` for the build's platform in `ProjectSettings/ProjectSettings.asset`: a platform with no entry there uses the default, not another platform's value, and `Inl_*` markers in the capture do not rule this out. No command changes the variant, so suggest the user set the build target's managed code variant to Instrumented in Player settings, rebuild, and set it back after the capture, because Instrumented adds profiler overhead to their later builds. If pass markers are still missing after that, suggest a frame capture in a GPU tool and compare each pass's share of the frame, not its milliseconds, because that tool measures under different conditions.
   - Some pass markers record CPU samples every frame but never GPU samples (in URP, for example `TAA` and the Bloom sub-steps), so their GPU time lands in the enclosing marker's self time and per-pass GPU ranking leaves them out. To spot them, look for render pipeline pass markers that have CPU samples (`profiler_markers --thread "Render Thread"` or `all`, with `--filter`) but no GPU record. When a wrapper such as `ExecuteRenderGraph` has notable GPU self time, say it holds unattributed passes, name the ones seen on the CPU side, and for a per-pass split suggest a GPU frame capture and comparing shares, not milliseconds.
   - Rank pass markers with `--sort total` and read `gpuTotalMs`, because their self time is near 0 when native markers nest inside them. Keep self time for the frame-time comparison above, because totals of nested markers count the same time twice.
   - Most GPU time can sit under the Render Thread even when it is correct. Attribute it to the Render Thread scopes, not to a worker.
5. Report what the checks found, then make the GPU-bound call in the skill's "GPU-bound?" branch, which also compares `mainActiveMs` and `renderActiveMs` with the GPU time, following the GPU hot path as in "Reading a marker".

### Trust labels and tile-based GPUs

`profiler_summary` returns `gpuTrust` (`level` `measured` or `unavailable`, `source` `counter` or `marker_root`, `reasons`), `gpuMissing`, `gpuValid`, `tiledGpu` (`null` when the Editor cannot say) and `notes`. `profiler_markers --domain gpu` returns `trust` per marker; `profiler_frame --domain gpu` returns `passTrust`. Reason codes: `no_gpu_samples`, `gpu_time_above_frame_time`, `frame_gpu_counter_missing`, `counter_marker_mismatch`, `frames_without_gpu_data`, `tiled_gpu`, `pass_time_collapsed`.

- `measured`: the frame total (from `counter`, or from `marker_root` when the counter is 0), or passes on a non-tiled capture.
- `estimated`: tile-based capture with spread-out pass times; the times are overlapping spans, an upper bound per pass, not costs that add up.
- `unavailable`: no GPU samples, invalid time, or `pass_time_collapsed`: one marker (on Quest, `ExecuteRenderGraph`) holds about all GPU time and the passes inside show near 0 ms. Per-pass and per-shader/material GPU cost and per-pass geometry cost are not in the capture; draw, triangle and SetPass counts are frame-level counters only (`profiler_counters`).

Quest recipe: use a Development build with the Instrumented managed code variant and the GPU area on; set CPU and GPU clock levels fixed before recording; connect over USB `adb forward`, not Wi-Fi; for a per-pass view, record a Perfetto render-stage trace and `ovrgpuprofiler` alongside and compare each pass's share of the frame, not its ms; judge the frame against the headset's budget (13.9 ms at 72 Hz, 11.1 ms at 90 Hz).

## Launching an Editor

Ask the user before launching, because it starts a long-running process.

1. Open the project with the Editor binary the user names, for example `<build>/WindowsEditor/x64/Release/Unity.exe` on Windows or the `Unity` binary inside the `.app` on macOS, with `-projectPath <project> -logFile <folder outside the project>/editor.log`.
2. Run `unity status` every 30 seconds until it reports `ready`. `starting` can last several minutes while the project imports; treat it as stuck after 10 minutes.
3. If it never reaches `ready`, search the `-logFile` log for `error CS`. Compile errors from a stale built-in package copy block the Pipeline server. Take the failing package's name from the `error CS` file path (for example `com.unity.visualeffectgraph`). After the user approves each path, close the Editor, delete that package's folder in `Library/PackageCache`, and rename `Library/PackageManager/ProjectCache`, `ProjectCache.md5` and `projectResolution.json` (the project's package resolution cache, rebuilt on launch), because without that the package is not extracted again. Reopen the project and confirm `unity status` reports `ready`.
4. If the errors come back after the package was extracted again, or are CS1069 errors about a type forwarded to a module, the Editor build itself lacks a module package. Deleting caches will not help: stop and tell the user.

## Result quirks

- `cpuFrameMs` is the whole frame time, not CPU work. Read `mainActiveMs` and `renderActiveMs` for CPU work.
- `bottleneck` reports `cpu` or `gpu` only for frames over the Profiler's target frame time, so a capture that stays within budget shows neither.
- `profiler_counters` can list the same name twice (for example `Draw Calls Count`, `Vertices Count`) under different categories. Report the category of the entry you read, and mention the other entry's value when it differs.
- `profiler_frame` lists many thread names, often with many duplicates. Read the marker data, not the thread list.
- CPU aggregates over `--thread all` can return an empty `threads` field, so per-thread attribution is lost. Aggregate per named thread instead.
- `build status` can return an empty summary on success. Check the built Player exists.
- An Editor that exits during a recording (for example when a build finishes) leaves `profiler_record_status` reporting `EDITOR_NOT_RUNNING`, which is final: the recording is lost, so relaunch the Editor and record again.

## Full documentation

Read the command reference before the first command and again after any failure. In an embedded install it is at `Packages/com.unity.pipeline/Documentation~/commands/profiling-and-memory.md`; for a `file:` reference in `Packages/manifest.json`, at `Documentation~/commands/profiling-and-memory.md` in the folder it points to (resolve a relative path from `Packages/`); in a registry install at `<project>/Library/PackageCache/com.unity.pipeline@*/Documentation~/commands/profiling-and-memory.md`. Read it when a response field is not described here.
