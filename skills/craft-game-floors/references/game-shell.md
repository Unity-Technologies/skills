# Game Shell

> Craft reference for the `craft-game-floors` skill. **Load:** once the core loop works, before the feel pass concludes — and in any ad-hoc session, whenever the game boots straight into gameplay: such a build isn't done. UI construction mechanics live in the `create-ui` skill; this reference owns which screens exist and how they behave. Relative links in this file resolve to the skill directory. Confirm engine behavior against the linked documentation for the installed version before acting on it.

## The opinion

A game that boots directly into gameplay reads as a demo. The shell is formulaic — which is exactly why an agent should never skip it: it's an hour of work that changes what the artifact *is*.

## The minimum shell (four states, one state machine)

One state machine on one manager, because two owners drift apart. When the playable-loop floor's run-state owner exists, extend it rather than adding a second enum: its `Ready` is Title, `Running` is Playing, `Won`/`Lost` are Ended, and the shell adds only `Paused`. Otherwise, one `GameState` enum (`Title, Playing, Paused, Ended`). Every screen is a palette-styled panel (see [art-direction](art-direction.md) — default uGUI skin never ships; if no art bible or Palette source exists yet, run that reference first — it is the root dependency). On a fresh URP template, import TMP Essential Resources before the first text element ([TMP font assets](https://docs.unity3d.com/Packages/com.unity.ugui@<VERSION>/manual/TextMeshPro/index.html)); the exact failure and fix are in the table below.

- **Title** — the worked treatment below. **Backdrop is the live game scene**, gameplay HUD hidden. Free production value; no separate art, and the style uniformity is automatic.
- **Pause** — reached from a UI button in the HUD as well as any key, because a phone has no Escape. The button is always there, on desktop too; it is not one of the touch-only controls. `Time.timeScale = 0` + dimmed overlay; Resume / Restart / Quit. Audio ducks −6 dB (mixer snapshot, [game-audio](game-audio.md)). Feel/tween code must run on *unscaled* time while paused ([game-feel](game-feel.md)'s Tween has an unscaled path).
- **Settings** — Music and SFX sliders bound to the mixer parameters MusicVol and SFXVol (the audio floor's exposed names, [game-audio](game-audio.md)). Probe before binding: `mixer.GetFloat("MusicVol", out _)` must return true; if there is no mixer, bind the audio floor's static gain layer instead — and if there is no audio at all, run that floor first. That's the floor; more is expansion scope.
- **Ended** — win/lose banner as a *moment* (milestone recipe from [game-feel](game-feel.md)), the run's numbers (score/level/time), Restart + Title. Restart must produce a clean run — re-enter via scene reload or a real reset path, never leftover state.

## Worked title treatment (imitate this, then vary)

- **Layout**: game name centered at ~60% screen height, the shell's largest text; prompt line centered at ~25% height, small, letter-spaced uppercase. Nothing else on screen — no placeholder menus.
- **Palette roles**: name in the palette's accent with a soft shadow in the palette's darkest value; prompt in the neutral light tone at ~70% alpha; any scrim behind text is the darkest palette value at 60–80% alpha, never pure black.
- **Backdrop camera (3D)**: slow idle orbit of the play space, roughly 4–6°/s, framing the character or centerpiece off-center (rule of thirds); or a locked wide shot if the scene reads better still.
- **2D delta**: the backdrop is a slow parallax pan, not an orbit — pan across the level at ~0.5 units/s with background layers moving at fractional speeds.
- **Prompt text**: "tap or press any key" (or the real bind), accepting a pointer press as well as a key, alpha pulsing 0.5↔1.0 over ~1.6 s on unscaled time — motion is what marks it interactive.

## Tap, safe area, one orientation

Read this before the first UI element, the HUD included. These rules keep the screens usable on a
phone without rebuilding them, and they apply to the screens this session builds; a layout already
in the project stays, with the gap named in the report.

1. **No screen is key-only.** Every choice is a UI control a pointer can press; a key may
   duplicate it.
2. **A press on UI is not a press on the game.** Pointer input reaches both UI and actions unless
   the game stops it, so an action that a pointer or touch binding can fire checks that the
   pointer is not over UI before it acts. Read `handling-input-target-ambiguity.md` in
   `<project-folder>/Library/PackageCache/com.unity.inputsystem@*/Documentation~/` (older package
   versions may name it differently) for the supported way: the test belongs in
   `Update`, so the action's callback records the press and `Update` acts on it.
3. **Scale with the screen.** uGUI's Canvas Scaler and UI Toolkit's Panel Settings both go on
   Scale With Screen Size, unless the `create-ui` skill's own rules call for constant pixels (pixel art).
4. **Stay inside the safe area.** Put the HUD and menus under one root that a small fitter
   component resizes to [`Screen.safeArea`](https://docs.unity.com/en-us/engine/<VERSION>/script-reference/unityengine/screen/safearea.md), because notches and rounded corners cover the
   edges. Scrims, the pause dim and the fade overlay stay full-bleed outside that root. Give the
   fitter a public method that applies a given rect: it uses the method itself, and the check
   below feeds it an inset.
5. **One orientation.** Lay every screen out for portrait or for landscape, chosen from the genre,
   because a layout built for one breaks in the other. On a game this session created, set
   [`PlayerSettings.defaultInterfaceOrientation`](https://docs.unity.com/en-us/engine/<VERSION>/script-reference/unityeditor/playersettings/defaultinterfaceorientation.md) by eval to match (for landscape,
   auto-rotation limited to the two landscape sides) and list it under settings edited. On an
   existing project leave the setting and name the orientation the new screens assume.

## Transitions

Every state change crosses a 0.3 s fade (one fullscreen black-from-palette overlay, alpha tween on unscaled time). Hard cuts between screens read as broken.

## Failure modes (verify by capture, not compile)

| Exact error / symptom | Root cause | Fix |
|---|---|---|
| `Value cannot be null (source)` on the first `TextMeshProUGUI` | fresh URP templates ship without TMP Essential Resources, so the default font asset is null | import the essentials first — editor-side `TMPro.TMP_PackageResourceImporter.ImportResources(true, false, false)` — then recreate the element |
| UITK text input renders at zero width despite an authored width | the default theme's flex-basis collapses it | set `flex-basis` explicitly on the input |
| UITK panel renders dark with no warning | an unresolved `var(--token)` in the stylesheet | define or correct the token |
| UITK styles silently absent | a `.tss` that `@import`s a `.uss` written in the same batch can drop it | author the `.uss` in its own pass, or inline the styles |

## Verify

Drive the full loop headlessly via `unity-cli` (eval state changes + capture each screen): boot → Title frame, pause → Paused frame, end → Ended frame, restart → clean second run. "Clean" is asserted, not eyeballed: eval-read the state enum (the run-state owner's, or `GameState`) at each step to confirm the transition landed, re-read the run counters after restart (score/XP/level back at initial values), and read the Editor log for a zero console-error count. Then the phone checks, by eval except where one says to read a script. The first two are written for uGUI; on UI Toolkit, pick at the same point with the panel's `Pick` and expect the control or one of its children.

1. An EventSystem exists.
2. With a run in progress, raycast from it at the centre of the HUD's pause button. The click handler of the first hit (`ExecuteEvents.GetEventHandler<IPointerClickHandler>`) is that control; a fade overlay left blocking it fails here. Invoke the control and read the state: Paused.
3. For each action a pointer or touch binding can fire, read the script that handles it and confirm the over-UI test from rule 2, in `Update`.
4. Feed the safe-area fitter a rect inset on all four sides, convert the HUD root's corners to screen points, assert they are inside it, then re-apply the real safe area. The Game view reports no insets, so only an inset you supply can fail.
5. Read the scaling mode: it is the value rule 3 names.

Caveat when driving via `eval`: a timed-out eval may still have executed — mutations are not idempotent-safe; long work goes through `run_script`.

## Expansion scope

Save slots and persistence, options that persist (audio, quality, language via `localize-unity-project`), input rebinding UI, accessibility (text size, contrast, screen-shake toggle), controller/focus navigation, credits and legal screens.
