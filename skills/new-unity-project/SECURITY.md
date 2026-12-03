# Security notes: new-unity-project

This skill has the agent install Unity Editors and packages, create a cloud-linked project, run C#
inside the user's Editor (the visual baseline), write one small bootstrap script into the project,
append one line to the project's CLAUDE.md or AGENTS.md, run the telemetry floor (which adds a
package, uploads the game's event registry and custom event schemas to the project's own cloud
project and adds its own one-line note to that file), and — only on the user's yes — upload a
WebGL build to Unity Play as a public listing. Automated skill scanners flag several of these as
powerful capabilities. They are intentional, and limited by the safeguards below.

## Accepted risks

| Risk | Capability | Why it is accepted |
|---|---|---|
| `SEC_POWER_CAP` | Runs C# in the user's Editor | It only reaches the Editor the user already has open, on their own machine, as that user; the commands sit behind the Pipeline capability gate. No code fetched from a remote source is run — the agent runs C# it writes from this skill's and its delegated skills' own recipes. |
| `SEC_FILE_WRITE` | Writes one bootstrap script (Step 6) and appends one line to CLAUDE.md/AGENTS.md (Step 11); when the telemetry floor runs, the `instrument-game-telemetry` skill adds its own one-line note to that file, and the other files it writes are listed in its own security notes | These writes land inside the project the skill just created and all are surfaced before they run: in paved mode as notice with an opt-out on the assumptions manifest ("say the word to change any of these") and, for the telemetry note, in the one line the floor opens with, in guided mode as per-step asks that are true consent. All are reversible on a word, and the scope section caps the skill at exactly one bootstrap script. |
| `SEC_PUBLISH` | Uploads a WebGL build to Unity Play as a public listing on the user's account (Step 10) | Publishing is a human gate that is never consumed: the agent asks once after Step 9's commit, says plainly that a yes uploads the scene as it currently stands publicly (Step 9's playable loop on the paved path, the raw template on a `--bare` run), and waits. The upload runs only through the CLI's own publishing command on the signed-in account — network egress of the build and nothing else — and its confirmation flag is passed only because the user just answered that same question. An editing URL in the result is handed over as the author's page to finish, never presented as a playable link, and an accepted upload is never retried (a retry would create a second public listing); a timeout or unclear outcome is reported as uncertain and checked on the user's listings page, never retried blind. |
| `SEC_INSTALL` | Installs Editors, modules, packages, and (with the user's yes) agent skills | Installs go through the Unity CLI's own commands and the PackageManager API — never `curl \| sh`, never hand-edited manifests. Skill installs always ask first (Before Step 1). Versions and the package list are declared before installing; the one exception is the telemetry package, which the manifest and the floor's opening line name and whose exact version the `instrument-game-telemetry` skill picks at its floor and the report states. |
| `SEC_CLOUD` | Creates a cloud-linked Unity project with diagnostics per the CLI's defaults | The link is `projects create`'s own default behavior, narrated to the user from the create result. Sign-in is a human gate: it runs only after the user's yes, and the user completes it in the browser. `--bare` and the link opt-outs are honored on the user's word. The telemetry floor, run through the `instrument-game-telemetry` skill, uploads the game's event registry to that same cloud project's active environment (production included) and registers its custom event definitions project-wide, without a separate prompt: in paved mode this is declared on the assumptions manifest before the create launches and declined with a word there, and in guided mode it is asked before the floor. It reaches only the user's own project on their signed-in account and changes no game behavior. A later upload replaces the registry; event definitions are versioned (a fix is a new version), and the floor announces itself. Once wired, the game sends its gameplay events to that same cloud project, on the build targets that support it and only while Engine Diagnostics is enabled, a state create reports and this flow never changes; traffic from the Editor during verification is marked as test traffic. That skill's own security notes cover the upload and what it writes. |

## Mitigations

- **The manifest is the notice-and-opt-out surface** in paved mode: every assumption — the file
  writes and the cloud-link narration included — prints in one block before the create launches,
  and any line reverses on a word. Consent in the strict sense comes from guided mode's per-step
  asks; paved mode's bar is that nothing runs unannounced and nothing irreversible reaches players or
  anything outside the user's own project (telemetry's versioned event definitions stay inside it).
- **Human gates are never consumed.** Sign-in, license activation (including accepting the Unity Personal EULA and the Unity Editor Software Terms, which `unity terms accept --yes` records only after that yes) and publishing the game each run only after the user says yes to a question the agent asks and waits on.
- **Only the user's own Editor and account.** Everything runs on this machine as this user.
- **No remote code.** All executed C# comes from this skill's text and its delegated skills.
- **Named commands first.** Where a dedicated `unity` command covers a step, the skill uses it.
