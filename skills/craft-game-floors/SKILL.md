---
name: craft-game-floors
description: "Makes a Unity game playable and finished: core loop, art style, lighting, juice, sound, menus, saves, look scoring. Use for a first playable version, or one with no goal or win state, programmer art, a flat or silent feel, or polish needs."
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
---

# Craft Game Floors

A functional game that looks and feels like programmer art reads as a failure to the person who
asked for it. This skill is the craft layer: **floors** — disciplines where every game needs a
minimum and the engine's defaults are unacceptable — each carried by a reference below with
opinionated values, worked examples to imitate, and a verify step. The floors are the heart of the
**paved** path (Unity's default scaffolding for agent-built games: assumptions declared up front,
reversible on a word); in this skill, "paved" simply means these floors are always on unless the
user declines one.

**Before starting any floor or diagnosis, open and read the matching reference below and the Unity
docs pages it links** — your engine knowledge may be out of date, wrong, or for a different
version. Name the files and pages you read in your report. **Do only what's asked. Don't change
unrelated assets or files. Avoid long explanations.**

Two ways in, same floors:

- **During project creation** — the `new-unity-project` skill loads this one and carries the
  floors through the build in the order below.
- **Mid-project, on any craft ask** ("fix the look", "add sound", "it feels flat", "make a title
  screen", "score it") — jump straight to the matching reference, after the mid-flow check below.

**Scope by the ask**: a request that authorizes changes ("fix", "add", "polish") gets the floor
applied; an assessment-only ask ("score it", "what should I fix?") gets the scored board and
recommendations, with no project modifications until the user says go.

## Entering mid-flow

The references assume an **art bible** (style statement + fixed palette) and, where audio meets
UI, the **mixer handshake** (exposed params `MusicVol`/`SFXVol`). On an existing project, run
these in order before the asked-for floor:

1. **Restore point** — confirm a clean commit to roll back to, or create one, before any change.
2. **Render pipeline** — read `GraphicsSettings.currentRenderPipeline`: the look floors' verifies
   are written for URP; on Built-in or HDRP, apply the opinions, name the pipeline gap, and skip
   the URP-typed checks.
3. **Art bible** — look for a `Palette` type or an art-bible note (CLAUDE.md, docs); if none
   exists, write the three-line bible from the game's current look first — retro-tinting later is
   the expensive order.
4. **Identity (live floor only)** — verify player identity with a live probe (services
   initialized and a PlayerId present), never by assuming an earlier setup step ran.
5. **Scope the done gate** to the surface you touched: a title-screen session scores the shell
   and look axes, not the whole board.

**A floor fills an engine default, never a developer's choice.** If the project already has its
own controller, camera, shader, palette or style, keep it, apply only the floor's opinions that
don't conflict, and name the difference in the report. Write an art bible only from choices the
developer has made, and ask before adding one mid-project.

## The floors — numbered in build order, read each at its moment

1. [art-direction](references/art-direction.md) — before the first material, light, or UI element
2. [scene-lighting](references/scene-lighting.md) — with the visual baseline (3D)
3. [toon-shading](references/toon-shading.md) — when the art bible picks a cel/toon style (3D)
4. [camera-rigs](references/camera-rigs.md) — first gameplay camera (has a 2D section)
5. [placeholder-assets](references/placeholder-assets.md) — first missing asset
6. [character-motion](references/character-motion.md) — first moving character (3D-leaning)
7. [playable-loop](references/playable-loop.md) — once the character moves: close the loop (one verb, one goal, one pressure, win/lose, restart) before any content; a default, so a stated shape without win or lose (a sandbox, a toy) wins
8. [game-feel](references/game-feel.md) — the feel pass, after the loop
9. [vfx](references/vfx.md) — with the feel pass (has a 2D section)
10. [game-audio](references/game-audio.md) — before done
11. [game-shell](references/game-shell.md) — before done (2D backdrop delta). Before the first TextMeshPro text, import TMP Essentials (see the reference's failure table).
12. [live-floor](references/live-floor.md) — with the shell (services before gameplay code)
13. [game-telemetry](references/game-telemetry.md) — on a build session, after the live floor and before the done gate: the game's own moments instrumented and verified (mechanics: the `instrument-game-telemetry` skill). Part of a build's minimum, not polish: a small or quick build still runs it. A single-floor touch-up skips it.
14. [visual-scorecard](references/visual-scorecard.md) — **the done gate, always last; run it once a playable loop exists — or, on a stated shape without win or lose, once the parts of floor 7 that fit are in** — creation runs included, since floor 7 closes theirs.

Mid-project asks enter at the matching number and pull earlier floors only as the mid-flow check
requires (the bible, the pipeline, the identity probe). An ask that claims a finished game is a
build session: it also runs the live floor, telemetry and the done gate. An ask that names several
floors is a touch-up of those floors, because the user asked for nothing beyond them.

**Resolving `<VERSION>` in the references' doc links** — prefer WebFetch of the exact page over
WebSearch: for `docs.unity.com/en-us/engine/<VERSION>` manual and script-reference pages, use the
project's Editor stream (e.g. `6000.3`) from `ProjectSettings/ProjectVersion.txt`, and the same
stream for the remaining `docs.unity3d.com/<VERSION>/Documentation` pages; for
`docs.unity3d.com/Packages/<package>@<VERSION>` pages, use the installed package's major.minor
from `Packages/manifest.json` or the `Library/PackageCache` folder name; the
`docs.unity.com/en-us/<service>.md` services pages are unversioned.

Routing follows the game's 2D/3D nature; **the 2D look floor (sprite art direction, 2D lights,
sprite placeholders) is not yet covered** — on a 2D game, say so at those beats rather than
applying 3D instructions. The scorecard's 2D anchor set still applies.

## Nothing a phone must undo

A game built under these floors may go to iOS and Android in a later session, so what this skill
builds must reach a phone as a build, not a port. A desktop or web target alone does not set this
aside. A platform or design the user states that excludes touch does (a keyboard strategy game, a
console title), and so does a word from the user, as with any floor.

1. **Check the project's input first.** Read `Packages/manifest.json` for `com.unity.inputsystem`,
   and `activeInputHandler` in `ProjectSettings/ProjectSettings.asset` (0 legacy, 1 Input System,
   2 both). Without the package, or at 0, never install or switch it, because that restarts the
   Editor and breaks the input already there: read keys the way the project already does, give
   taps through UI controls, skip rules 2 and 3, and name the gap in the report.
2. **Input goes through [actions](https://docs.unity3d.com/Packages/com.unity.inputsystem@<VERSION>/manual/Actions.html), never a direct device read.** First read the Input System's
   pages below from `<project-folder>/Library/PackageCache/com.unity.inputsystem@*/Documentation~/`,
   and only the `.md` files in that folder, because the rest of `Library` is slow to search and the
   online page names differ between versions. Older package versions may name these files differently:
   - `Actions.md` — what an action is and how code reads one.
   - `about-project-wide-actions.md` — the actions asset a template registers for the whole project.
   - `on-screen-controls.md` — the on-screen stick and button.

   Use the actions asset
   the project already has (templates register one project-wide); create one only when there is
   none. Each action writes to gameplay code through a public method or value, from its
   `performed` and `canceled` callbacks, subscribed in `OnEnable` and removed in `OnDisable`,
   because project-wide actions outlive a scene reload and a value polled each frame overwrites
   what a check sets. Gameplay code never reads `Keyboard.current`, `Mouse.current`,
   `Touchscreen.current`, `Gamepad.current` or the legacy `Input` class, because a direct read
   must be rewritten for touch and no check can drive it.
3. **Every action the player needs has a touch route:** a touch or pointer binding on the action,
   an on-screen control that feeds one of its bindings, or a UI control that calls the same public
   method. One finger can't do two jobs: when movement is on an on-screen stick, the verb takes an
   on-screen or UI control, and a pointer or primary-touch binding left on its action is removed
   or guarded, or it fires twice. Show on-screen sticks and buttons only on a touch device, so a
   desktop build looks unchanged: put them behind one public switch that defaults to
   [`Application.isMobilePlatform`](https://docs.unity.com/en-us/engine/<VERSION>/script-reference/unityengine/application/ismobileplatform.md). That value is false in the Editor, so every check that needs
   them turns the switch on by eval first and restores it after.
4. **Read [game-shell](references/game-shell.md)'s "Tap, safe area, one orientation" before the
   first UI element**, the HUD included.

**Scope.** On a game this session created, the template's actions asset and scripts are yours to
change. On an existing project, what was there at the restore point is the developer's: keep their
code, only add to their actions asset (never change or remove a binding), and say in the report
what you added and what is still keyboard-only.

## The boundary (what this skill is not)

This skill owns **opinionated creation and floors** — which values, in what order, to what bar.
Catalog neighbours own **mechanics on existing setups**: volume/post mechanics →
`urp-postprocessing` · routing sources into existing mixer groups → `route-audio-to-mixer-groups` · audio
import/memory → `optimize-audio` · UI framework choice and construction → `create-ui` · font assets →
`optimize-text-mesh-pro` · backend services → `build-live-game` · telemetry events, their
registry and verification → `instrument-game-telemetry` · pixel-perfect 2D →
`configure-2d-pixel-perfect`. When an ask is purely mechanical, route there; when it's "make it good," it's
this skill, which then delegates the mechanics. If this index wants to grow, the new thing is a
catalog skill routed by the prompt, not another floor — a floor must apply to *every* game.

## The done gate

A craft session ends with [visual-scorecard](references/visual-scorecard.md)'s board — scored
frames, not a green compile. In order:

1. **Score** all six axes per the scorecard. All six at 3 or better is the floor.
2. **Fix pass** — anything below 3 gets its fix before done (assessment-only asks: scores and
   recommendations, no fixes). If a fix doesn't work, reread the relevant reference and its
   linked documentation before trying variations. On a build session, the scorecard's lower-tier
   check follows this pass.
3. **Console** — confirm zero console errors with `unity command console status`, and go no
   further with console checks unless the user asked for proof or a specific fault is in play.
   Command names come from the project's Pipeline package and vary by version (older ones name
   it `console_status`), so confirm the installed name with `unity command` first.
4. **Play check** — enter Play mode once and read the touched behavior's state through
   `unity command script eval` (the `unity-cli` skill's play-mode verification reference has the
   loop), adding no logging or screenshots for the purpose. Never leave verification code in the
   user's script. Never build logging or detection they didn't ask for. If the fix pass or this
   check fails, reread the relevant reference and its linked documentation before trying
   variations.
5. **Build proof** — on a build session (a creation run, or any session whose claim is a finished
   game), run the player build and confirm the artifact exists, per the scorecard's build-proof
   section. A single-floor touch-up skips this step, the same way it scopes the board.

## Final report

State: which floors ran and which references were read · the board (or the scoped axes) before and
after the fix pass · every incidental side effect — packages installed, files or settings edited,
assets imported — and any follow-up the user needs · on a build session, the telemetry floor's
state (verified, wired not verified, planned not wired, or not run) with what was uploaded · any
floor skipped or gap named (the 2D look floor, a declined install, a missing neighbour skill), so
the user knows what deeper guidance was skipped · the touch routes added, anything still
keyboard-only, and the one orientation the screens were laid out for.

## Common mistakes

- **Polishing without a bible** — fixing one object's look against no palette; write the
  three-line bible first, even mid-project.
- **Replacing a developer's choice with a floor recipe** — an existing custom controller,
  camera, shader or palette stays; the fix pass never swaps it for the floor's default.
- **Treating a floor as a feature** — floors are defaults; the user declines one with a word, and
  the decline is recorded in the report, never argued.
- **Running the mechanics from memory** when a neighbour skill owns them — route and delegate.
- **Skipping the done gate** because the change was small — scope it down instead.
- **Applying 3D look instructions to a 2D game** — name the gap instead.
- **Reading the keyboard in gameplay code** on an Input System project, or leaving pause on a key
  alone — the game then has to be ported before it can run on a phone.
