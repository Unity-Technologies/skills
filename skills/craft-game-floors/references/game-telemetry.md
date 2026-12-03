# Game Telemetry

> Craft reference for the `craft-game-floors` skill. **Load:** on a build session only (a creation run, or any session whose claim is a finished game), once the [live floor](live-floor.md) has run or been skipped and before the done gate. A single-floor touch-up never pulls this floor, the same way it skips the build proof: mention in the report that telemetry is available, and stop there. Events, the event registry, wiring and verification live in the `instrument-game-telemetry` skill, with their documentation links; this reference owns when the floor runs, what it hands that skill, and what the report says. A direct ask to add, fix or migrate telemetry goes straight to that skill, never through this floor. Relative links in this file resolve to the skill directory.

## The opinion

A build that reports nothing can't answer the first questions its maker asks after the first playtest: where players stop, which run was too hard, whether the last change helped. Creation is the cheap moment to wire telemetry — one run-state owner holds every transition and there are no older call sites to map — and a retrofit later is the expensive one. So by default every finished build leaves these floors instrumented: the game's own moments, as that skill's survey finds them (runs and their outcomes, screens, and whatever else the game has), declared once, sent through one API, and verified from the stream before the done gate.

**It is a default, not a mandate, and it is part of a build's minimum:** a small or quick build still runs it, and it is not the logging or detection this skill's other rules keep out. The user declines it with a word, and the decline goes in the report, never argued.

## Before the floor runs

Check these in order, and stop at the first that fails, because each later check is wasted on a project the earlier one rules out:

1. **The project is cloud-linked.** Read `cloudProjectId` in `ProjectSettings/ProjectSettings.asset`; empty means unlinked. An unlinked project sends nothing at all, so skip the floor with that cost stated rather than wiring calls that go nowhere. Never link the project to Unity Cloud or sign the user in to make the floor run, because both are the user's decisions.
2. **The game has no analytics of its own.** Calls to another analytics SDK, or to a wrapper around one, mean the telemetry skill would take its retrofit route, which changes existing code and waits on the developer. That is their ask to make, not a floor: skip, name what was found, and offer the retrofit in the report.
3. **The skill is loaded.** If `instrument-game-telemetry` is missing from the client's skills, ask once whether to run `unity skill install <client>` (never install without a yes, because it changes the user's agent setup). A creation run already asked before its first step, so don't ask again there. Declined → skip the floor and state the cost: the build sends no telemetry.
4. **Commit the build as it stands.** That skill rolls back to a restore point when its changes fail, and the earlier floors' work must not be what a rollback discards.
5. **Say what is about to happen** in one line before the floor starts, not as a question: telemetry is being added with the `com.unity.insights.events` package, the game's event definitions will be registered in the project's own cloud project, and one line will be added to the project's `CLAUDE.md` or `AGENTS.md`. Then run it, unless the user has said no.

Everything else is the telemetry skill's own check: the package and its version, the Editor version, and which build targets deliver. Whether anything is sent follows Engine Diagnostics, which that skill reads and this floor never changes, because that switch is the developer's.

## What this floor hands the telemetry skill

The earlier floors already built what that skill needs, so point it at them rather than leaving it to rediscover them:

1. **The run-state owner** from [playable-loop](playable-loop.md). Runs and outcomes are sent from its transitions: one subscriber on its events, never calls scattered through gameplay code, because a second place that decides "the run ended" drifts from the first.
2. **Public transitions.** That skill verifies by driving the game through the owner's public start, win and lose members. A transition reachable only through private state can't be driven, and the floor then ends unverified.
3. **Identity as it stands.** Where the game already signs in (the creation flow's bootstrap, or the live floor's passed probe), that skill adds no second sign-in, so don't wire one for it. Where the user declined player accounts earlier in the session, carry that to the telemetry skill as the developer's decision: no sign-in is added, and events carry no player id. Where the game has no sign-in and nobody declined one, that skill adds anonymous sign-in with the telemetry, as its own plan line.
4. **A new game's route.** A game with no analytics of its own takes that skill's new-game workflow, which runs without questions: it reads the game, declares what it found, wires, uploads and verifies, then reports what it did. Don't add questions of your own in front of it.

## Order — after the live floor, before the gate

The telemetry skill starts from a survey of what the game has. Run it before the shell and the screens are missing from its inventory; before the live floor, the save and the score submit are; either way the inventory needs a second pass. Run it after the done gate and the gate's console check and play check never see the wiring. So: live floor → telemetry → done gate.

## What that skill does without asking

Know these before the floor starts, so nothing it does reads as a surprise in the report:

- **It installs its package** at the version its own rule picks. Don't install the package from this floor.
- **It uploads the game's event registry** to the project's own cloud project, and registers a definition for each custom event the game needs. A later upload replaces the registry; definitions are versioned, so a fix is a new version and earlier ones stay listed. Both configure the user's own project and change no game behavior, which is why neither is the creation flow's publish step and neither needs a separate yes.
- **It appends one line to the project's `CLAUDE.md` or `AGENTS.md`** (creating the file when the project has neither), telling later sessions to update the registry before the wiring when content is added.
- **On a game with no sign-in, it adds anonymous player sign-in** (the authentication package and one bootstrap call), so events carry a player id.

List each in the final report with what was installed, uploaded and written.

## Verify

The floor is done when the telemetry skill's own Verify passes; don't re-derive its checks here. Carry its result into this skill's final report as one of four states, because "telemetry added" reads as coverage the build may not have:

- **Verified** — that skill's Verify passed.
- **Wired, not verified** — the wiring is in, but its Verify did not pass or could not run; give that skill's reason.
- **Planned, not wired** — it stopped before wiring (the package could not be installed, or no Editor was reachable); name the unblock.
- **Not run** — the floor was skipped by a check above or declined; give the reason.

Beside the state, give the registry upload and schema results as that skill reported them, and repeat any build target it named as one that delivers nothing. Then the done gate runs as usual: its console check covers the new code, and its play check confirms the loop still closes with the subscriber attached.

## What the floor deliberately excludes

Purchase and ad events (they are wired from the monetization skills' callbacks, so they follow those integrations), vendor analytics SDKs, and migration of existing analytics: each is an ask the `instrument-game-telemetry` skill takes directly. Consent prompts, dashboards and queries over collected data belong to neither this floor nor that skill.
