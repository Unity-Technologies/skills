---
name: analyze-profiler-captures
description: "Investigates why a Unity game or Editor is slow from Profiler captures: finds hitching frames and traces the CPU or GPU hot path to the code. Use for hitches, frame drops or GC spikes, or to read a capture. Not for web build size, loading or speed."
---

# Analyze Profiler captures

Find why a capture is slow: open it as a session, rank its frames, then follow the hot path from a frame down to the marker that costs the time. Each operation below is a named Unity CLI command; [references/pipeline-backend.md](references/pipeline-backend.md) maps every operation to its command and arguments.

## Important

- Do only what's asked. Don't change unrelated assets or files. Avoid long explanations.
- Create a restore point you can roll back to if your changes fail: before editing project files, copy only the files you will change to a folder outside the project, because a copy inside `Assets` or `Packages` is imported and can break compilation. Package folders under `Library` need no copy, because the Editor regenerates them.
- Note the current Play mode before recording, ask before changing it or `editor set_auto_tick` (unless the command reference says `profiler_record` manages auto-tick itself), and restore what you changed once the recording completes, because a restore point does not bring them back. No command reads the auto-tick state, so when it is unknown, tell the user you turned it on and ask whether to leave it on or turn it off afterwards.

## Before you start

1. Read `m_EditorVersion` from `ProjectSettings/ProjectVersion.txt`. The report names it, because the Profiler data an Editor records differs between versions.
2. Run `unity status`, as the `unity-cli` skill describes, to confirm a connected Editor. Capture analysis runs inside the Editor, so there is no other way to read a capture. A non-zero exit with no Editor listed (`STATUS_NO_INSTANCES`) means none is running. If no Editor runs and the user wants a locally built one, see "Launching an Editor" in the reference.
3. Run `unity command diagnostics` and confirm `profiler_session` is listed. If it is missing, tell the user the installed `com.unity.pipeline` package predates capture analysis and that `unity pipeline upgrade` updates it, then stop.
4. Warn the user that opening a capture replaces what the Profiler window shows, because the Editor holds one Profiler history and loading a capture overwrites it.
5. Open and read [references/pipeline-backend.md](references/pipeline-backend.md) and the command reference it links to (see its "Full documentation") before running anything, and name the files you read in your response, because your training knowledge about Unity might be out of date, incorrect, or for the wrong Unity version. For the package documentation, read only the `.md` files in the single `<project>/Library/PackageCache/com.unity.pipeline@*/` subfolder, or in `<project>/Packages/com.unity.pipeline/` for an embedded install, or in the folder a `file:` reference in `Packages/manifest.json` points to (resolve a relative path from `Packages/`), not other Library or PackageCache folders, because searching them takes too long. The project files the steps below name (project settings, the capture folder, the project source, the Editor log) are fine to read.
6. Run `unity command console status` and note `groundTruth.consoleErrors`, so the final checks can tell new errors from ones that were already there.

## Reading a marker

Apply these at each marker while following the hot path.

- Read the marker's `description` first. It is the Profiler's own note on what the marker means and what to check next, and is omitted when the Profiler has none.
- Read the children of every marker before stopping, because self time covers only work outside its children.
- Self time over 10% of the frame on a marker that is not a wait or an engine marker: it is a cost in its own right, so go to the code for it, and keep following the costliest child too. A wait goes to "Waits". An engine marker with this much self time is still the cost: report it with its `path`, and look at the project settings and scene objects that drive it (for example physics settings for `Physics.Simulate`), because there is no project code behind it.
- In every case, and when self time is under 10%, follow the child with the highest `percentOfParent`, even when none is over 50, because several mid-sized children can still hold the cost. Stop at a marker with no children, or whose children together are under 10% of the frame.
- Pass through render-pipeline wrappers (`UniversalRenderTotal`, `RenderCameraStack`, `RecordAndExecuteRenderGraph`), because they only contain the work.
- `Inl_X` is code `X`.
- Engine markers are not user code: `PlayerLoop`, `EditorLoop`, `Update.`, `PostLateUpdate.`, `Gfx.`, `Render.`, `Physics.`. Custom markers can have any name, including one without a dot such as `Pathfinding`, so decide ownership from the marker's `description` and by searching the project source for the marker name.

## Workflow

Run the steps in order. Pass the `sessionId` from step 2 to every later operation. Run a branch from "Branches" only when the question calls for it, before step 7. A branch that records again restarts at step 1, after you close the old session.

A command that cannot answer exits non-zero and writes no result. Read the reason before retrying; the error codes and what to do for each are in "Errors" in the reference. If a command or fix fails, go back and reread the command reference (see "Full documentation" in the reference) before trying again.

1. **Get a capture.** Use the `.data` file the user names. Otherwise list the `.data` files in the folder `profiler_record` saves to (see "Recording a capture" in the reference), and offer to reuse a recent one that matches the target and question, because recording again costs the user time. If none fits, ask before recording, because recording can enter Play mode or change Editor ticking. Choose the recording target as "Choosing a target" in the reference describes, and ask before building or launching a Player. Then record one (see "Recording a capture" in the reference) and ask them to reproduce the slow behavior while it records, because a capture of an idle Editor shows nothing useful. For a GPU question, enable the GPU area explicitly (`--areas CPU,GPU`), because the GPU Usage module is off by default.
2. **Open a session.** Keep its `sessionId`. Reopening the same file returns the same session. Loading replaces the Profiler history, so the command refuses until it is confirmed: pass `--confirm true` once the user has accepted the warning from "Before you start", or `--dry-run` first to see which frames would be lost.
3. **Summarize.** Read `spikes`, `cpuFrameMs.median` and `bottleneck`. `cpuFrameMs` is the whole frame time, not CPU work; CPU work is `mainActiveMs` and `renderActiveMs`. Compare a spike against the median: a spike far above it is a one-off, while a median that is already over budget is a steady cost. A steady median at a round frame-rate cap (for example about 33.3 ms, the 30 fps default on mobile platforms with VSync off) with a waiting Render Thread usually means a cap, not a bottleneck: check `vSyncCount` and `Application.targetFrameRate` before calling it CPU- or GPU-bound.
4. **Which frames hiccup or allocate?** Summarize again sorted by CPU time or by GC allocation, and read `hiccup` on each spike. A hiccup frame is far above the median, so it is the better one to break down than the slowest frame of a steadily slow capture.
5. **Why is this frame slow?** Break the frame down. Read `hotPaths` and `hotLeaf` as the starting point, then apply "Reading a marker" at each marker. When `hotLeaf` is a wait or sits under one (for example `WaitForJobGroupID` above `ExecuteRenderQueueJob`), take the leaf from `topSelf`, and only when it lists nothing but waits use `profiler_markers` with the waits excluded, because the path followed the wait, not the work. Read `topSelf` and `topGc`: each entry has a `sampleId` and a `path`. Exclude waits by their exact marker names when ranking the cost (for example `WaitForLastPresentation`, `Gfx.WaitForPresentOnGfxThread`, `WaitForTargetFPS`; take the names from the frame's own markers, because `--exclude` matches whole names), because a thread that waits shows large totals that are not work. In a capture recorded with call stacks, also exclude `Profiler.Callstack`, because it is recording overhead (see "Recording a capture" in the reference). Keep a second read without `--exclude` for the gap test in "Waits".
6. **Read a sample and its objects.** Pass the `sampleId` with its `frame` and `thread`; if you only know the marker, pass its name path instead, such as `PlayerLoop/Update.ScriptRunBehaviourUpdate` (a `/`-separated path from the thread's top marker). The read returns the node's `percentOfThread` and its children's `percentOfParent`. A `sampleId` is valid only for the frame and thread it came from. If a path segment is missing, the command exits `NotFound` and its error lists the child names where it stopped: pick from those. When the sample has `objects`, report each object's `gameObject.name`, `name` and `type`, and `objectCount` when it is larger than the list. When `objectsFrom` is present, the objects belong to that parent sample (for example a script's `Update`), not to the sample itself: say so. Find the object in the project by those names and its type. Never use `entityId` to look it up: it is the id from the recording session, and a loaded capture's ids do not match the open Editor.
7. **Close.** Run `profiler_close --session all`, so the Editor drops the cached frame views, and confirm the result reports `closed`. If it does not, read the error against "Errors" in the reference and run it again. Confirm any Editor state you changed to record, such as Play mode or `editor set_auto_tick`, is back to what you noted or what the user chose.

## Branches

- **Many frames.** To find what costs the most over many frames, aggregate markers on the thread the question names: the main thread unless the user asks about another. Use all threads only for capture-wide questions, because a marker on a worker or render thread can outrank the main-thread cost. Rank by `selfPercent`, then follow `heaviest` to the worst instance. One frame can mislead, because a marker that is cheap per frame can still dominate a capture.
- **Waits.** When `WaitForJobGroupID` dominates, or the main thread's `topSelf` entries from the read without `--exclude` add up to under about 70% of the frame time, a thread may be blocked on another. The 70% is a rough hint, not proof: `--limit` caps the list and the reference lists markers that are always left out, so a smaller sum can still be normal. Rule out an intentional idle first: a target frame rate or VSync cap leaves a gap too, so check the project's settings before reporting a block. Read the sample with a related thread (`Job.Worker 0` or `Render Thread`) and follow `related` to what it waits for.
- **GPU-bound?** For a GPU-first question, read "GPU workflow" in the reference first: it covers recording and checking the GPU data, and this branch makes the call. When `bottleneck` is `gpu` or the leaf is `Gfx.WaitForPresent*`, the CPU may be waiting for the GPU, but `Gfx.WaitForPresent*` can also be a wait for VSync or frame pacing, so it is not proof. Aggregate the GPU markers (`selfPercent`, `heaviest`; rank render pipeline passes by total as "GPU workflow" describes) or break down the frame in the GPU domain, then decide:
    - Read `gpuTrust`, `gpuMissing`, `gpuValid`, `tiledGpu` and `notes` from the summary first, and `trust` on each GPU marker: label every GPU finding `measured`, `estimated` or `unavailable` with its reason. When the passes are `unavailable` (`pass_time_collapsed`, as on a tile-based GPU such as Quest), report the frame GPU time with its source, say per-pass and per-shader GPU cost was not measured, and never rank or call passes cheap by their near-0 ms; suggest the platform GPU tools and comparing shares, not ms.
    - GPU time larger than the frame time (`gpuFrameMs` or its fallback above the frame time of the same frames, or any single GPU sample's self time above its frame time): the GPU data is invalid, so report the GPU-bound question as "cannot determine" with the values, compare pass shares only with caution, and suggest the platform's GPU frame capture tool.
    - No GPU samples (the capture had the GPU Usage module off): nothing was measured, so say the GPU question cannot be answered and offer to record again with GPU capture on (see "Recording a capture" in the reference).
    - CPU worker threads with render work but no GPU samples: GPU attribution is incomplete, so say so before any per-pass conclusion.
    - Measured GPU time (`gpuFrameMs`, cross-checked as "GPU workflow" describes) at least about 90% of the frame time: call the capture GPU-bound only if `mainActiveMs` and `renderActiveMs` are both under about 90% of the GPU time or the Render Thread waits on the GPU, because CPU and GPU overlap and a CPU thread as long as the frame limits it just as much. Otherwise report both as near the limit. Between about 80% and 90%, call it GPU-bound only if the Render Thread is also waiting on the GPU, otherwise report it as not GPU-bound, and give the measured percentage either way.
    - Below that, report it as not GPU-bound even when `bottleneck` says `gpu`, and say that the field and the measured GPU time disagree. Then check the project's VSync and target frame rate settings and the Render Thread samples for what the CPU is waiting on.
- **GC.** Start from `topGc`, or aggregate markers sorted by GC allocation, then read that sample with callstacks and use `allocations` and `callstack` to name the allocating code. If none were recorded, record again with GC allocation call stacks on (see "Recording a capture" in the reference), because a capture cannot be re-analyzed for call stacks it never stored. Don't read timing from that capture without excluding `Profiler.Callstack`.
- **Counters.** List the counters, then summarize the chosen ones.

## Final checks

- Every session you opened is closed, and any Editor state changed for recording is restored.
- Run `unity command console status` again and confirm `groundTruth.consoleErrors` is zero, or did not grow past the count from "Before you start" when errors already existed, because the counts cover the whole Editor session, not only this task. Stop there unless the user asked for proof or a specific fault is suspected; then enter Play mode once, reproduce it, and check the console again.
- The report names a leaf marker with its `path` and the frame it came from.
- If a command or the analysis did not work, reread the relevant pages of the command reference (see "Full documentation" in the reference) before reporting.

## Final report

Tell the user:

- the capture and the Editor version;
- the frame or frames inspected;
- every GPU finding with its trust label and reason (`measured`, `estimated`, `unavailable`), as `finding [label: reason]`;
- the `bottleneck`, and for a GPU question the GPU-bound call with the GPU time against the frame time, which source the GPU time came from, and any GPU data caveat from the reference's "GPU workflow";
- the leaf marker with its `path`, self time and `description`, plus the Unity object it ran for (`gameObject.name`, `type`) when the sample has `objects`;
- the code or setting to look at next;
- side effects: Play mode or auto-tick changes and whether each was restored, the Profiler history that loading replaced, and any recording or Player build you made, with its path;
- follow-up the user needs to do, such as turning auto-tick back off or recording again.
