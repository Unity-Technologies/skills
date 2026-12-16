# Example report

A worked example of the build time workflow's report, built from one `targets analyze` run.

The user asks: "Why are the builds of win-release slow, and what should I change?"

The target, named "Windows Release", builds Windows desktop on Windows Standard (`win11_standard_v2`, Windows 11), with Git and a Library cache inherited from the project. Of its 12 builds in the last 30 days, all succeeded, none was clean, and all ran with the same settings. The only scenario whose signal shows is the file timestamp restore.

The report:

```text
**1. Verdict.** `win-release` spends most of its billable time checking out over its 10 warm builds (88, 87, 86, 85, 84, 83, 82, 81, 80, 79): 1830 s of a median 2795 s (65%). Each of those builds also waited a median 5.0 min before it started, most of it for a build machine to start, which isn't part of the billable time. No target setting is known to shorten machine start-up.

**2. Phases.**

| Part | Baseline build 88 | warm median, builds 88, 87, 86, 85, 84, 83, 82, 81, 80, 79 |
|---|---|---|
| Wait, outside billable time | 5.1 min | 5.0 min |
| - `orgConcurrencyLimitSeconds` | 0.0 min | 0.0 min |
| - `targetConcurrencyLimitSeconds` | 0.0 min | 0.0 min |
| - `queuedSeconds` | 0.2 min | 0.2 min |
| - `machineStartupSeconds` | 4.9 min | 4.8 min |
| checkout | 1834 s (65%) | 1830 s (65%) |
| cacheRestore | 142 s (5%) | 140 s (5%) |
| build | 620 s (22%) | 620 s (22%) |
| cacheSave | 161 s (6%) | 160 s (6%) |
| upload | 44 s (2%) | 45 s (2%) |
| Billable | 2801 s | 2795 s |

**3. Changes to consider**, largest first:
1. **Consider a cache strategy that doesn't restore file timestamps**
   - Signal: git yes, cache `library`, step 1610.0 s of the 1834 s checkout (88%).
   - The most it can remove: 1610 s, the time it touches now. That's a ceiling, not a predicted saving.
   - Consider a workspace cache, or a Boost Disk on this Windows 11 builder, because with a Library cache a script walks the repository and updates file timestamps on every build. Neither runs that step.
   - Current value: `library`, inherited from the project. Changing it on this target overrides it there only, and leaves the project's other targets as they are.
   - It may not help when restoring a workspace cache would take longer than the step does now (this target's workspace is 41 GB), or when most builds are clean, because a clean build restores no cache.
   - Cost: a workspace cache uses a lot more storage. A Boost Disk needs a paid DevOps plan, and it's billed for as long as it exists, used or not, until the target is deleted or its cache type changes.
   - Change it: in the dashboard, open the target's Basic settings > Caching. For a workspace cache, select Cache entire project / workspace. For a Boost Disk, select a Boost Disk size, which also sets Boost Disk as the cache type. Either way, the first build after the change starts with an empty cache. Set it back: `unity pipeline cloud-build targets update win-release --name 'Windows Release' --remote-cache-strategy inherit --cloud-org <org> --cloud-project <project>`.
   - Doc: https://support.unity.com/hc/en-us/articles/48569551612692
   - Doc: https://docs.unity.com/en-us/build-automation/optimize-build-speed/select-caching-strategy

**4. After a change.** Wait for three builds after a change before judging whether it helped, because the first build after a cache change starts with an empty cache, and one build varies too much to judge.

**5. Not analyzed.**
- Builds 78, 77: timelines not read, because only the ten newest successful builds' timelines are.

**6. Docs read.** https://support.unity.com/hc/en-us/articles/48569551612692, https://docs.unity.com/en-us/build-automation/optimize-build-speed/select-caching-strategy.

**7. Side effects.** I only read this target's settings, builds, timelines, steps and change history, and 1 of its build logs; the project's settings and its list of targets; the machine types for this builder; 2 documentation pages. I changed nothing. The reads are saved in `/tmp/build-time-win-release.json`, which you can delete.
```
