# Game telemetry on the paved path — new-unity-project reference

### Contents

- The default
- The manifest line
- Guided mode
- Step 9: running the floor
- Step 11 and the report
- When the floor does not run

## The default

Game telemetry is on when the project is cloud-linked, and a request to keep the game small trims
game content, never this floor. It runs as `craft-game-floors`' telemetry
floor, after the live floor and before the done gate, and the `instrument-game-telemetry` skill
does the work: it reads the finished game, declares its events, uploads the event registry, wires
the events and verifies the stream, asking the user nothing about what it authors. The floor and
its log collector are a paved default, not logging or detection the user didn't ask for.

The wired game sends its events to the user's own cloud project only while Engine Diagnostics is
enabled. Create reports that state in its result and this flow never changes it, because
the switch is the user's. The telemetry skill says how it is read on the project's Editor version
and which build targets deliver.

## The manifest line

Fill the manifest's telemetry placeholder with one of two forms, so the floor is declared before
the create launches and reverses on a word like every other line:

- **On** (cloud-linked, the skill available, not a `--bare` run): "game telemetry on via
  `instrument-game-telemetry`: adds the `com.unity.insights.events` package; uploads the game's
  event registry to this cloud project's active environment and registers its custom event
  definitions project-wide (versioned, so a fix is a new version; no game behavior changes); adds its own one-line note
  to the project's CLAUDE.md or AGENTS.md"
- **Off:** "game telemetry off (<reason>)", with the reason from the list that ends this file.

When Step 3 finds the cloud link failed, or the user changes a line in a way that turns telemetry
off, say so with the rest of the reconciliation.

## Guided mode

Guided mode prints no manifest, so ask once before the floor whether to add game telemetry, and
say what the On line says. After a yes, the telemetry skill still asks nothing of its own.

## Step 9: running the floor

Read this section again when the floor is next, because the first read was many steps earlier.

1. **Check that it should run**, against the list that ends this file.
2. **Commit the build as it stands**, so the telemetry skill's restore point is the finished game
   and not Step 8's template.
3. **Carry the user's earlier decisions to the telemetry skill as theirs.** If the user declined player
   accounts, it adds no sign-in and no authentication package. If the user declined its note, or
   any write to `CLAUDE.md` or `AGENTS.md`, it writes none (remove the line if it is already
   there) and the line goes in the report instead.
4. **Add its package with the package commands.** The package is not part of the Step 5 pass:
   the telemetry skill picks the exact version by its own rule. That rule describes adding a line
   to the project's package manifest; here make the same change through
   `unity-package-management`, never a hand edit, so the Editor resolves and locks it like every
   other package in this flow. If no registry the project uses offers the package, that skill
   stops after its plan.
5. **Run the floor, without asking before its uploads or its note.** `craft-game-floors` carries
   it in its own order. When that skill is not loaded, or its loaded copy lists no telemetry
   floor, run `instrument-game-telemetry` directly at the same point: after the live floor, or
   after the loop when there is none, and before the done gate. Say so in the report. Telemetry
   is a paved default whether or not a manifest printed: announce the floor in one line as it
   starts, not as a question. The line says game telemetry is being added, with the
   `com.unity.insights.events` package, the game's event definitions registered in this cloud
   project, and a one-line note in the project's CLAUDE.md or AGENTS.md. A no from the user at
   any point is a decline. Step 10's question covers the public upload of the game and Step 11's
   covers the baton line; neither covers these. The ask-first guardrail in the main skill file
   still covers every other write to that file.
6. **Commit the note in Step 9's closing commit** and list it in the report.

## Step 11 and the report

- **Only when the floor ran:** after an IAP or ads integration in the hand-off, go back to
  `instrument-game-telemetry` so purchase and ad events are wired from the new callbacks, or list
  that as a follow-up, because the floor ran before those callbacks existed. When the floor did
  not run, never start it from Step 11: list it as a follow-up.
- The final report gives the floor's state as one of four: verified; wired, not verified;
  planned, not wired; not run. Beside it, say what was installed, uploaded and written. The other
  files the telemetry skill wrote are in its own report.
- Repeat what the telemetry skill's report says about build targets that deliver nothing. When
  Step 10's build is one of them, say so when asking to upload it and again next to the link, so
  the user does not expect events from that build.

## When the floor does not run

Each case gets the Off manifest line when it is known in time, and one line in the report: the
build sends no telemetry, and why. Never wire telemetry, add its package, link the project or
sign the user in to get around one of them, because each is the user's decision.

- **A `--bare` run:** telemetry is unwired along with identity, saves and ranks.
- **The project is not cloud-linked, or sign-in was declined:** an unlinked project sends nothing
  at all.
- **The user turned diagnostics off for the project:** nothing would be sent.
- **`instrument-game-telemetry` is not available:** missing and its install declined, or the
  install could not deliver it.
- **The user declined it,** on the manifest or in guided mode.
