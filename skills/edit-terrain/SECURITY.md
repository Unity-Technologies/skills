# Security notes: edit-terrain

This skill can have the agent run C# in the user's live Unity Editor with `unity command script eval` (and `script eval_file` on Pipeline before 0.10), to read terrain state and change the terrain the user asked about: its heights, layer paint, trees, details, holes and settings. Automated skill scanners flag running code in the Editor as a powerful capability. It is intentional, and it is limited by the safeguards below.

## Accepted risks

| Risk | Capability | Why it is accepted |
|---|---|---|
| `SEC_POWER_CAP` | Runs C# in the user's live Editor through `unity command script eval` | It only reaches the Editor the user already has open, on their own machine, as that user, so it grants nothing they couldn't do themselves. The skill uses it to read terrain state, and to change the terrains, terrain layers and tree and detail prototypes the request names, with every change recorded for the Editor's Undo. |

## Mitigations

- **Only the user's own Editor.** The code runs in the Editor open on this machine. It can't reach another machine or another user's Editor.
- **Capability gate.** `script eval` is only available when the project's Pipeline package provides it.
- **Changes only what the user asked for.** It edits only the terrain areas and settings the request needs, never a whole terrain unless asked, after the skill's restore point or terrain snapshot, and records each request as one Undo step. It reads state through `script eval` instead of adding logging or detection code to the user's scripts.
- **Nothing left behind.** The skill tells the agent never to leave verification code in the user's scripts, and to create a restore point before changes.
- **No deletion the user did not ask for.** Terrain snapshots, which cannot be brought back once deleted, are deleted only when the user asks, after a dry run that reports how many and how much space.
- **No remote code.** The agent runs C# it writes itself. The skill fetches Unity documentation to read it. The skill never tells it to download or run other code.
