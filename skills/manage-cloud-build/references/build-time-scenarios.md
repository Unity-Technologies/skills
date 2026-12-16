# Build time scenarios

Situations that show in a target's own builds, what to consider for each, and the facts about each setting. Nothing here says how much a change helps, because only the target's builds after the change show that. Doc pages without a host are under `https://docs.unity.com/en-us/build-automation/`. Unity Manual pages are listed in [topic-map.md](topic-map.md). Relative links in this file resolve to the skill directory's `references/` folder, where this file sits.

## Contents

- How to use this file
- Part 1: Scenarios
  - Wait
  - Checkout
  - Cache
  - Build
  - Upload
- Part 2: Settings
  - Wait settings
  - Git executable
  - Cache strategy
  - Machine type
  - Builder OS
  - Development Build and other build options
  - Unit tests, Addressables and build scripts
  - Build output compression level
- Not to suggest

## How to use this file

1. Each scenario starts with a **Signal**: a rule over fields of the `targets analyze` JSON, under `data`. Apply it to mark the scenario as showing, not showing, to check, or unknown. Suggest a scenario's change only when it shows, because the same change can slow another project down.
   - `baseline` is `details[0]`. The Unity step is `baseline.steps.unityStepMs`, or `baseline.buildPhaseMs` when that's null.
   - "X is 25% of Y" means X divided by Y. "Most" is over half, and "much", "large" or "a large share" is a quarter or more.
   - A rule is unknown when a field it needs is null, because that read failed or the build doesn't record it. Never read a null as zero.
   - Each rule ends with its seconds, which rank the changes in the report.
2. The scenarios are starting points, not a checklist. If the target's data shows a large step or share no scenario covers, say what you see, with its figures, and that no build setting is known to change it. Suggest a change for it only with a doc page that supports it.
3. Word each suggestion as guidance: "Consider X, because Y." Give its **May not help when** with it, because every change has cases where it doesn't pay off.
4. The most a change can remove is the measured time of the phase or step it touches. Say that, and never more, because only builds after the change show its effect.
5. Give every **Cost** line with its suggestion, because a change that shortens builds can raise what the organization pays. Never give a price: name what grows, and link the page that says so.
6. Before you suggest a setting, read its entry in Part 2, because its flag, limits and requirements are there.
7. Never suggest a setting listed under Not to suggest, at the end of this file, even when a doc page recommends a value, because that section says why this target's builds can't support the change.

## Part 1: Scenarios

### Wait

**The organization's concurrent build limit**
- Signal: `signals.waits.orgLimitDelayedBuilds` is 2 or more. The wait isn't part of the billable time, so give it in minutes of wait, never as a saving. Seconds: `signals.waits.orgLimitMedianMs`.
- Consider, as three options with a May not help each: spacing this project's builds apart, starting them at a time when the organization runs fewer builds, or raising the organization's limit (Part 2, Wait settings).
- Why: once the organization reaches its limit, Build Automation queues its other builds (`manage-consumption-costs.md`).
- May not help when, for spacing builds apart: builds in the organization's other projects hold the slots. Give the share of each wait this project's own builds held a slot, `orgQueue.heldShare.medianPercent`, and how many of `orgQueue.heldShare.counted` waits had none held (`noneHeld`), as measured facts, not a bound, because queued builds don't always start in the order they were created. Name the targets in `orgQueue.sameMinuteTargets`, because those are the builds a caller can space apart.
- When the wait began: if `orgQueue.onset` isn't null, say in the Verdict when the builds began to wait for the limit, with what `onset` shows changed then, and ask the user to check whether the organization's limit or plan changed then, because no read shows either.
- May not help when, for a quieter time: the organization is at its limit then too. When `orgQueue.offHours.builds` holds three or more builds, give their `orgLimitWaitMs` beside `orgQueue.offHours.usualMedianWaitMs`. Draw no conclusion from fewer, because one build's wait varies too much to judge.
- May not help when, for a higher limit: the organization's plan doesn't allow a higher limit, which the dashboard shows.
- Cost: the limit keeps costs predictable, and a higher one lets more builds bill at once (`manage-consumption-costs.md`).

**The target's own earlier build**
- Signal: `signals.waits.targetLimitDelayedBuilds` is above 0.
- Consider: fewer automatic builds (Part 2, Wait settings).
- Why: a build waits for the same target's previous build, so a higher organization limit doesn't shorten this wait.
- May not help when: the team needs a build for every commit.

**Machine start-up**
- Signal: `signals.waits.machineStartupMedianMs` is above 0, and at least 2 values in `signals.waits.machineStartupMs` are 3 or more times it.
- Consider: no target change. Follow Part 2, Wait settings, Machine.
- Why: no target setting changes it.

### Checkout

**Restoring file timestamps takes most of the checkout**
- Signal: `signals.checkout.git` is true and `signals.checkout.cacheStrategy` is `library`, and `baseline.log.timestampRestoreMs` is over half `baseline.timeline.checkoutMs`. That figure times the build log's `git_update_timestamps.py` line, which runs on every such build, often for seconds, so only a share this large counts. Seconds: `timestampRestoreMs`.
- Consider: a workspace cache, or a Boost Disk on a Windows 11 builder, because neither runs this step.
- Why: with a Library cache, a script walks the repository and updates file timestamps ([Why is the checkout phase for Android builds slow](https://support.unity.com/hc/en-us/articles/48569551612692)).
- May not help when: the target's restore of a workspace cache would take longer than the step does now, or most of its builds are clean.
- Cost: a workspace cache uses a lot more storage, and a Boost Disk is billed while it exists (`optimize-build-speed/select-caching-strategy.md`).

**Git on Windows with Cygwin**
- Signal: `signals.checkout.operatingSystem` is `windows`, `signals.checkout.git` is true, `signals.checkout.windowsGitBinary` is `cygwin`, and `signals.checkout.checkoutMs` is 25% of `signals.checkout.billableMs` or more. Seconds: `checkoutMs`.
- Consider: the Native Git executable (Part 2, Git executable).
- Why: the page compares the Native and Cygwin executables. Read it before you suggest the change (`optimize-build-speed/choose-git-executable.md`).
- May not help when: the page names a case where Cygwin fits better, such as a repository with Linux symlinks.

### Cache

**Builds start without a cache**
- Signal: every class in `signals.cache.analyzedClasses` is `clean` or `uncached`. It doesn't show when `signals.cache.accelerator` is true, because a Unity Accelerator already serves the builds' imported assets. Nor when `signals.cache.cachedBuilds` isn't empty and `cachedMedianBillableMs` is at least `uncachedMedianBillableMs`, because this target's own history already shows a cache not helping.
- Consider: for uncached builds, a cache strategy (Part 2, Cache strategy). For clean builds, what starts them clean, from `signals.cache.cleanBuilds[].causedBy` and `target.scheduleCleanBuild`, instead of a strategy, because a clean build restores no cache.
- Why: the caching page describes what each strategy keeps between builds (`optimize-build-speed/select-caching-strategy.md`).
- May not help when: the target builds rarely, or its builds stay clean.
- Cost: a cache is stored between builds, and a workspace cache uses a lot more storage than a Library cache.

**Checkout and the cache take a large share on Windows 11**
- Signal: `target.operatingSystemVersion` starts with `windows11`, and `target.settings.remoteCacheStrategy.value` is `library`, `workspace` or `none`. Then either holds:
  - `signals.boostDisk.checkoutAndCacheMs` is 25% of `signals.boostDisk.billableMs` or more. When `signals.boostDisk.approximate` is true, say the figure is approximate.
  - A `compare.boostDisk[]` entry has `matches` true and a `medians.billableMs` of at most 0.75 times `compare.own.billableMs`, because its builds show what the disk does on this project. An entry with `differs` is a comparison only, because the difference could explain its time.
  - Seconds: `checkoutAndCacheMs`.
- Consider: a Boost Disk (Part 2, Cache strategy).
- Why: the caching page describes what a Boost Disk keeps between builds (`optimize-build-speed/select-caching-strategy.md`).
- Own history: when `signals.boostDisk.byOtherCacheType` isn't empty, give what those builds billed and how long they checked out beside this target's current builds, before any other target, because it is the evidence this project gives first.
- Compare: give each `compare.boostDisk[]` entry, or say the project has no Boost Disk target on this platform and branch. For the first entry with `matches`, give a table of its `medians` beside `compare.own`, with its builds and dates. Its rows are billable, checkout and cache restore, the build phase, upload, and everything else, the cache save included. Add a Builder row when its `builderStepRecords.theirs` and `.ours` differ, and say part of the difference may come from the builder. Say the figures come from another target, and name its machine and dates when they differ from this target's. Treat a build phase under 0.9 times this target's `compare.own.buildTimeMs` as shorter.
- May not help when: most builds are clean, because a clean build restores no cache, or the target builds rarely, because the disk bills while it sits unused. Give `signals.boostDisk.windowCleanBuilds`, `window.builds`, `signals.boostDisk.windowDays` and `signals.boostDisk.newestCreated`. Never say the target doesn't build rarely, because whether those figures are rare is the user's call, and the disk bills whether or not it's used.
- Cost: a Boost Disk needs a paid DevOps plan and is billed for as long as it exists, used or not (`optimize-build-speed/select-caching-strategy.md`).

**A workspace cache with a long restore and save**
- Signal: `target.settings.remoteCacheStrategy.value` is `workspace`, and `signals.workspace.warmRestoreMs` plus `warmSaveMs` is 25% of `warmBillableMs` or more. Give `signals.workspace.workspaceSizeBytes` in GB with it. Seconds: the restore plus the save.
- Consider: comparing a Library cache, on a copy of the target first.
- Why: a workspace cache stores the whole workspace, so it moves more data. The caching page says how it compares, so only a comparison on this project settles which is faster here.
- May not help when: the project's checkout is slow, because a Library cache checks out the source on every build.

**A build started without its cache**
- Signal: `signals.cold.builds` isn't empty. Unknown when `signals.cold.recorded` is false. A clean build's restore reports `skipped`, so it isn't a miss.
- Consider: nothing, when the history explains it: the target's first build (`firstBuild`), the first build after a cache strategy, Unity version or builder OS change, or after a clean build. Otherwise, name the builds and say they didn't reuse the cache.
- Why: the cache is kept per Unity version and builder OS, and a new strategy starts empty (Part 2, Cache strategy).

### Build

**Shader compilation takes much of Unity's build**
- Signal: `baseline.log.shaderSpanMs`, from the first `Compiling shader` line to the last, is 25% of the Unity step or more. Then check `baseline.log.variantsAfterStripping`, the variants left `After scriptable stripping`, and keep the scenario only when that total is large too. Seconds: `shaderSpanMs`.
- Consider: stripping the shader variants the project doesn't use, or a machine type with more cores (Part 2, Machine type).
- Why: the stripping page says removing unneeded variants can reduce build time (the Manual's Shader variant stripping page, for the baseline's Unity version). The machine page says when a Premium machine fits (`optimize-build-speed/choose-machine-specification.md`).
- May not help when: the project needs those variants at runtime, or the machine page's caveat holds: a higher tier doesn't necessarily build faster.
- Cost: a Premium machine is priced higher (the machine page links the pricing) and needs a paid DevOps plan.

**Unity's build runs a second time**
- Signal: `baseline.log.tundra.ranTwice` is true, and `secondRunMs` is 25% of the Unity step or more. Unknown when `ranTwice` is false and `longestRunMs` is null, because some Unity versions write no `Tundra build success` line, so the log doesn't show how many times Unity built the player. Seconds: `secondRunMs`.
- What the figures mean: `firstRunMs` times the run that Unity repeats, and `secondRunMs` times the repeat. `cause` is the log's `Additional run caused by:` text, which names the change that started it, such as a timestamp change, and its file. A second run of a few seconds isn't a second build of the player.
- Consider: no setting, because no doc page ties the second run to one. Give the second run's seconds and the file `cause` names, as a cause no scenario covers. When that file is under `Library/`, `compare.secondRun` lists up to three other targets with this platform and whether each built the player twice, from its `tundra`, and for which file. Say which have it, as facts about other targets. If one with `sameRevision` true built the player once, say the project's source alone doesn't start it, and point at no project setting or package, because no data ties the second run to one. Never say from one log that the file changes on every build. Check this before the next scenario, because the second run falls inside Unity's build step and can make post-processing look longer.

**The player's post-processing takes most of Unity's build**
- Signal: `baseline.log.postprocessMs` is over half the Unity step, and `baseline.log.il2cppCodeGenLines` isn't 0. When `postprocessWithoutSecondRunMs` and `unityWithoutSecondRunMs` are set, compare those two instead, because the second run falls inside post-processing. Seconds: `postprocessMs`.
- Current value: no read shows this Player Setting, so say its value isn't known, and ask the user to check **IL2CPP Code Generation** in the Player Settings first, because it may already be set. The `IL2CPP_CodeGen` lines mean the player builds with IL2CPP.
- Consider: the IL2CPP code generation option that optimizes for build time, a project setting, named as the page for the baseline's Unity version names it, because its label differs between versions. It's saved in the project, so once committed, it applies to every target that builds that branch. To set it back, the user picks the value they found, because no read shows it.
- Why: the IL2CPP introduction page lists that option among those that can reduce build times (the Manual's IL2CPP page, for the baseline's Unity version). Give that reason with the page's "can", never a stronger claim, because only builds after the change show its effect on this project.
- May not help when: the game's runtime performance matters more, because the option can slow the game at runtime.

**The build phase holds more than Unity's build**
- Signal: the held time is `signals.buildPhase.unitTestMs` plus `baseline.steps.addressablesMs`. Seconds: the held time.
  - It doesn't show when `signals.buildPhase.unitTests` and `buildAddressables` are false, `buildScripts` is empty, and the held time is 0. However much longer the build phase is than the Unity step, the rest of the gap is builder work no build setting is known to change, such as licensing or fetching the Unity log.
  - When `buildScripts` isn't empty and the held time is under 25% of `baseline.buildPhaseMs`: unknown when `baseline.steps.unityStepMs` is null; check when `buildPhaseMs` minus `unityStepMs` is 25% of `buildPhaseMs` or more, comparing the build script steps in `baseline.steps.outsideUnityStep` with this rule; otherwise it doesn't show.
  - Otherwise it shows when the held time is 25% of `baseline.buildPhaseMs` or more.
- Consider: what holds the time (Part 2, Unit tests, Addressables and build scripts). The most it can remove is the seconds they hold.
- May not help when: the tests or scripts are needed, which is the user's call.

**Unity's build is heavy on a lower machine tier**
- Signal: both parts must hold, because a lower tier alone isn't the signal. Unknown when `signals.machineTier` is null. Seconds: the Unity step.
  - `signals.machineTier.belowTop` is true, and `baseline.steps.unityStepMs` is over half `baseline.billableMs`. When that step is null, use `baseline.steps.buildPlayerMs` as a lower bound, never `buildPhaseMs`, because the build phase holds more than Unity's build.
  - One of the machine page's reasons holds: `shaderSpanMs` is 25% of the Unity step or more, `signals.workspace.workspaceSizeBytes` is over 50 GB, or `baseline.log.outOfMemory` isn't empty.
- Consider: a machine type with more cores and memory (Part 2, Machine type).
- Why: the machine page says when a Premium machine fits (`optimize-build-speed/choose-machine-specification.md`).
- May not help when: the page's caveat holds: a higher tier doesn't necessarily build faster, because that depends on how the project uses the machine.
- Cost: machine types are priced differently (the machine page links the pricing). A Premium machine needs a paid DevOps plan.

**Incremental builds are turned off**
- Signal: `signals.incremental.cleanBuildCache` is true, and `signals.incremental.buildProfilePath` is null.
- Consider: clearing **Disable Editor Incremental Builds** in the target's advanced caching settings in the dashboard.
- Why: the setting turns off incremental builds in the Editor (`advanced-build-configuration/overview.md`).
- May not help when: it was turned on to work around a build error, which may come back.

### Upload

**Compressing the build output**
- Signal: `baseline.steps.compressMs` is 25% of `baseline.timeline.uploadMs` or more, and 5% of `baseline.billableMs` or more. Unknown when `baseline.steps` is null or `baseline.steps.recordsBuilderSteps` is false, because only a builder that records its steps shows the compress steps. Seconds: `compressMs`.
- Consider: a lower build output compression level (Part 2, Build output compression level).
- Why: the page explains the levels and says to test before you choose (`optimize-build-speed/choose-build-output-compression-level.md`).
- May not help when: a larger file takes longer to upload than the compression saves, or the target is on the level the page calls the most efficient, so test a lower level before you keep it. When the current level is `1`, the default, the only level to try is `none`.
- Cost: larger artifacts take more storage and longer downloads.

## Part 2: Settings

- A setting whose `target.settings.<name>.inherited` is true takes its value from the project's settings. A `targets update` changes it for this target only, as an override. Say that changing it for every target that inherits it is done in the dashboard's project settings.
- Source control is git when `target.scm.type` is `git` or `oauth`, because an OAuth connection to GitHub, GitLab or Bitbucket checks out with git.
- Identify a machine by its label, `target.machineType` or `machineTypes[].label`, never by its name, because two machine types can share a name.
- Boost Disk and a Premium machine need a paid DevOps plan, which no read shows and no doc page states. Unless the user already said the organization has one or the target already uses one, don't list either as a change to consider, because the change can't be made without it. Send the report anyway, with the question about the plan that the workflow's Part 3 gives, because the rest of the report doesn't depend on it. List the change only once they say yes, and state the plan without a link.

### Wait settings

- **The organization's concurrent build limit.** Change it in the dashboard, as far as the organization's plan allows. This workflow doesn't read its current value, which the dashboard shows, so tell the user to note it before changing it. `orgQueue.delayed[].holders` lists, for each delayed build, this project's builds that held a slot during its wait. Name only those builds as ones it waited behind, never builds that were merely created at the same time. This workflow doesn't read the organization's other projects' builds. Doc: `manage-consumption-costs.md`.
- **Start times.** A build's `causedBy` says what started it. When `target.autoBuild` and `target.scheduleEnabled` are false, nothing in Build Automation sets the delayed builds' start times, so they change wherever those builds are started, such as a script that calls the API.
- **Automatic builds.** Change with `--no-auto-build` or a less frequent `--schedule`. Or turn on auto-cancel (`target.autoBuildCancellation`) in the dashboard: it cancels any pending or ongoing build when a new change is pushed, so a build already running is canceled too. Doc: `run-builds/run-builds-automatically.md`.
- **Machine.** No target setting changes `queuedSeconds` or `machineStartupSeconds`, so never suggest a machine type change to shorten either. Start-up time differs between machine types and varies by a minute or more between builds, so compare it only with the target's own median. If several analyzed builds wait several times that median, say to check the [Unity status page](https://status.unity.com/), then to [open a support ticket](https://support.unity.com/hc/en-us/requests/new?ticket_form_id=186883) with the organization and project IDs, the target and the build numbers.

### Git executable

`target.settings.windowsGitBinary`, for Windows builders with git source control only. Change it in the dashboard, for the project or for the target. Doc: `optimize-build-speed/choose-git-executable.md`.

### Cache strategy

`target.settings.remoteCacheStrategy`: `none`, `library`, `workspace` or `boostdisk`, or inherited. The restore splits into a download and an extract, and the save into a pack and an upload, which `signals.cacheCompression` gives as warm medians.

- Change with: `--remote-cache-strategy <strategy>`.
- A new strategy starts with an empty cache, so the next build runs without one.
- A clean build restores no cache, but still saves one.
- The cache is kept per cache type, Unity version and builder OS, and an Apple Silicon Mac keeps its own. A Unity version change, an OS switch or a move between an Intel and an Apple Silicon Mac starts with an empty cache. Another machine type change keeps it, except as Machine type says.
- Boost Disk: read the caching page's Boost Disk section for how to select it, its builder OS, and what a clean build or a smaller size does to it. Give its dashboard step as the change, because that step also picks the disk size, and the command only for the undo.
- A Boost Disk build records no cache restore or save phase. Give the target's checkout, restore and save seconds together as what those phases take now, which is the most the disk can remove from them, never as time it will remove, because only builds on the disk show its effect. When a `compare.boostDisk` entry matches, give its medians beside this target's instead, as facts about that target, because its builds show what the disk did on this project, its build phase included.
- Doc: `optimize-build-speed/select-caching-strategy.md`.

### Machine type

`target.machineType`.

- Change with: `--machine-type <label>`. `machineTypes[]` lists the machine types this builder can use, with their cores, memory, `sku` and data drive.
- If the organization's plan doesn't include a machine's `sku`, `targets update` still succeeds, but `builds start` is refused with a 403, and the service cancels an automatic build on that machine with `canceledBy` `billing-invalidsubscription`. A Premium machine needs a paid DevOps plan.
- A machine change keeps the cache, except a move between an Intel and an Apple Silicon Mac, which starts with an empty cache, as Cache strategy says.
- Doc: `optimize-build-speed/choose-machine-specification.md`.

### Builder OS

`target.operatingSystem`, `target.operatingSystemVersion`.

- Change with: `--builder-os` and `--builder-os-version`, on a separate target first, because the project may need tools that only its current OS has, and the first build on the new OS starts without a cache.
- The platform can fix the OS, so read the doc's table of platforms by builder OS before you suggest a change.
- Doc: `reference/supported-platforms-on-each-builder-os.md`.

### Development Build and other build options

`target.buildOptions`.

- A target with a `target.buildProfilePath` builds from the profile and ignores `buildOptions`, so give no `buildOptions` change for it, Development Build included.
- Development Build changes with `--development-build` or `--no-development-build`. It changes the player the target ships, and no doc page ties it to build time, so give it only when the user asks about it.
- Other options change in the dashboard.
- The builder matches option names ignoring case. A qualified name such as `BuildOptions.Development` matches nothing, so it does nothing. `AllowDebugging` does nothing without `Development`.
- Doc: the [BuildOptions](https://docs.unity3d.com/<VERSION>/Documentation/ScriptReference/BuildOptions.html) page, with `<VERSION>` the baseline's Unity version as major.minor.

### Unit tests, Addressables and build scripts

All three run inside the `build` phase.

- Unit tests (`target.unitTests`): `--run-unit-tests`, `--run-edit-mode-tests`, `--run-play-mode-tests`, and their `--no-` forms. They run as separate Unity launches. Turning them off also drops what they check, so leave that choice to the user. Doc: `reference/unit-tests.md`.
- Addressables (`target.buildAddressables`): `--build-addressables`, `--no-build-addressables`. Doc: `advanced-build-configuration/build-addressables-using-build-automation.md`.
- Build scripts (`target.buildScripts`): `preBuildScript`, `postBuildScript`, `preExportMethod` and `postExportMethod`. Change with `--pre-export-method` or `--post-export-method`, or in the project's own code. Doc: `advanced-build-configuration/run-custom-scripts-during-the-build-process.md`.
- Licensing and fetching the Unity log are in the `build` phase too. No setting changes them.

### Build output compression level

`target.settings.artifactCompressionLevel`.

- Change with: `--artifact-compression-level <level>`. The levels are `none` and `1` to `9`. `none` stores the files without compressing them.
- The page lists the outputs the level compresses. The builder uploads an Android APK or AAB as built and doesn't zip an iOS IPA, so the level doesn't touch them.
- Doc: `optimize-build-speed/choose-build-output-compression-level.md`.

## Not to suggest

- **The cache compression level** (`target.settings.cacheCompressionLevel`). No `targets update` flag sets it. A lower level shortens the pack and extract, and makes a larger cache, which lengthens the download and upload. Neither the builds nor the audit log record the level a build ran with, so they can't show which effect wins. If the user asks about it, give `signals.cacheCompression`: its level, whether it's inherited, and its four warm medians, with the caching page. Say the page recommends None for maximum performance, and that this target's builds can't show whether that holds here, so you don't suggest a change. If the user didn't ask, leave it out of the report, Not analyzed included, because naming the page's recommendation reads as a suggestion.
