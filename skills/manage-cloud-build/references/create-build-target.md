# Set up a build target

Relative links in this file resolve to the skill directory's `references/` folder, where this file sits.

Set up a Unity Build Automation build target for the local project and start its first build. The `targets plan` command in Step 1 reads what the project, its source control and the service show, and [target-settings.md](target-settings.md) turns that into every setting, check and command, so ask the user only for what neither settles.

## Contents

- Commands
- Glossary
- Step 1: Read the project
- Step 2: Settle the source control
- Step 3: Ask what the project doesn't show
- Step 4: Choose the settings
- Step 5: Show the summary
- Step 6: Create
- Step 7: Start the first build
- Report

## Commands

- **CLI check:** `unity pipeline cloud-build targets plan --help` and `unity pipeline cloud-build targets create --help`, because older CLI versions lack them. Before offering to make signing files, `unity pipeline cloud-build credentials <platform> generate --help`, because older versions can't make them either.
- Keep stderr out of any JSON you parse, because the CLI writes notices there.
- **Reads**, which you may run at any point: `unity auth status`, `unity cloud org current`, `unity cloud project current`, `unity command console status`, `unity logs --console --level error`, `--help` on any command, `unity vcs doctor` (Git only), `unity vcs setup --dry-run`, and `unity pipeline cloud-build targets plan`, `project get`, `connections`, `targets`, `targets get`, `tooling platforms`, `scm check-url`, `credentials <platform> list` and `credentials <platform> get`.
- **Writes**, which you may run only after the user approves the message in Step 5, because each one adds something to their organization or repository: `unity vcs setup`, `connections create`, `targets create` and `builds start`. The exceptions are `unity projects add` and `unity projects link cloud`, which run only when the user agrees to them. Run each one once. If it fails, report its error instead of running it again, because a second run can add a duplicate.
- Never run `targets update`, `builds cancel`, `unity vcs doctor --fix` or any other command that changes something that already exists, because this workflow only adds.
- Read the checkout only with read-only commands, such as the reads above and those in [references/source-control.md](source-control.md), because the user decides what changes in it. Never fetch, because that changes the checkout too.
- Never ask for, read or pass on a password, token or key, and never run `credentials <platform> upload` or `generate`, because each reads a password, and the conversation and your commands end up in logs. The user runs that signing command in their own terminal, with each password in the environment variable the CLI reads for it.

## Glossary

- **Connection**: the link between a Build Automation project and one repository, with the credentials to read it. A target builds from one connection.
- **Destination**: where the build goes: a store, such as Google Play or the App Store, or only the user's own devices and testers.
- **Free tier**: the builds an organization runs at no cost, as [Builds fail immediately](https://docs.unity.com/en-us/build-automation/check-build-results/troubleshoot-build-failures/builds-failing-immediately.md) describes.

## Step 1: Read the project

1. The project's directory is the folder that holds `Assets` and `ProjectSettings`: the path the user gave, or else the current directory.
2. Make one new temporary folder outside the project for this setup, because its reads and the restore point go there and another setup's files must stay out.
3. Run the command, with Step 4's options for each answer the user already gave, such as `--platform android`. Write the file as UTF-8, because Windows PowerShell's `>` writes UTF-16.

   ```sh
   unity pipeline cloud-build targets plan --project-path <dir> <scope> --format json > <temp-dir>/plan.json
   ```

   It reads the project's settings files, its source control with read-only commands and the project's connections, and with `--platform`, the service's tooling for that platform, the target names in use and the free tier. It creates nothing.
4. Read the whole file. Every field this file and [target-settings.md](target-settings.md) name is under `data`.
5. If the command fails, show the user its error, and stop. If the error says the folder isn't a Unity project, ask the user for the project's path instead. If sign-in failed, ask the user to run `unity auth login`. Never read the project by hand instead, because the later steps take every value from this command.
6. `readFailures` lists the reads that failed, and the fields they fill are null. For `cm status`, see Step 2. For any other read, run the command once more, because a service read can fail for a moment. If one still fails, show the user each `read` and `code`, and stop, because a setting built on a missing read can be wrong.

## Step 2: Settle the source control

`sourceControl` says which source control the project uses, and `connections.matchId` the connection that reaches it, if any.

1. **No source control** (`sourceControl.type` is null): ask the user whether the project is in Perforce, SVN or none.
   - **Perforce or SVN:** tell the user to set the target up in the Unity Cloud Dashboard, and stop, because the CLI can neither create nor check those connections. [Connect your version control system](https://docs.unity.com/en-us/build-automation/get-started-with-build-automation/connect-your-version-control-system.md) says which source control the service supports.
   - **None:** run `unity vcs setup <dir> --vcs uvcs --dry-run <scope> --format json`, which shows the Unity Version Control repository the setup would create. Its `data.uvcsPlan` gives the `repository`, the `organization`, whose server is `<organization>@cloud`, whether it's `billable`, and the `region`. The connection is the `connections.items` entry whose `type` is `plastic` and whose `url` is that server, if any. If the dry run fails, by its `errors[0].code`:
     - `PROJECT_NOT_REGISTERED`: ask the user whether to run `unity projects add <dir>`.
     - `UVCS_DRY_RUN_REQUIRES_CLOUD_LINK`: ask whether to run `unity projects link cloud <dir> <scope>`, which writes the link into `ProjectSettings/ProjectSettings.asset`.
     - `UVCS_REGION_REQUIRED`: ask which of `data.availableRegions` to use, and add `--vcs-region <region>` to the dry run and to Step 6's `unity vcs setup`.
     - Any other code: show the user the code and message, and stop, because the target has nothing to build from until it works.

     Ask because each command changes their project or organization. Run it only if they agree, then run the dry run again.
2. **Git:** if `sourceControl.remoteUrl` is null, tell the user to push the project to a hosted repository, and stop, because the build machines can't reach a local one. If `sourceControl.branch` is null, the checkout is on no branch: ask the user to check out the branch to build, then run Step 1 again, because the target builds a branch.
3. **Unity Version Control:** if `sourceControl.server` or `sourceControl.branch` is null, ask the user for the workspace's repository, server and branch, because the target needs all three, and to set the target up in the Unity Cloud Dashboard if they can't say. If `readFailures` lists `cm status`, it needs the user's sign-in, which [references/source-control.md](source-control.md) says how to ask for. Ask, then run Step 1 again.
4. **Connections that hide their URL:** the CLI prints a URL that holds a user name as `***`. If no connection matched (`connections.matchId` is null, and with no source control, item 1 found none) and `connections.hiddenUrlIds` isn't empty, ask the user which of those connections, by `name`, `type` and `id`, if any, is this repository, and use their answer as the connection. Do the same when the user says a connection reaches the repository under another URL.
5. **Git with no connection:** go on. The message Step 5 sends asks the user to connect the repository in the Unity Cloud Dashboard first, because the CLI can't give the build machines access to a Git repository: the service checks access with the organization's SSH key before it creates a connection, and the CLI can't show that key.

## Step 3: Ask what the project doesn't show

Your reply is one message holding only the numbered questions below that the user hasn't answered yet, because the settings need each answer. Leave out everything Step 1 found, such as a setting, blocker, warning or link, because Step 5's message shows those once the answers are in, and the answers can change them.

1. The platform: iOS, Android, WebGL, Windows, or another that `unity pipeline cloud-build tooling platforms <scope>` lists.
2. For Android or iOS, the destination: a store, or only their own devices and testers.
3. When to build: only when they start a build, after every push or check-in, or every day, week or month, as [Run builds automatically](https://docs.unity.com/en-us/build-automation/run-builds/run-builds-automatically.md) describes.
4. For Android or iOS, if `project.bundleIds` has none for the platform: the app's bundle ID.
5. For an iOS build, or an Android build going to a store: the path to each signing file the signing page lists, and for Android the key alias. If the user has none, offer to make new ones, and if they agree, ask where to save each file, outside the project. For iOS, also ask for an App Store Connect API key's `.p8` path, key ID and issuer ID, because Apple issues the certificate through that key.
   - For Android going to Google Play, ask whether the app is already in Google Play. If it is, ask for its keystore and don't offer a new one, because Google Play accepts an app's updates only when they're signed with the key it has on record for that app ([Sign your app](https://developer.android.com/studio/publish/app-signing)).
   - If the user declines, or the CLI check shows the command is missing, link [Android](https://docs.unity.com/en-us/build-automation/sign-build-artifacts/sign-an-android-application.md) or [iOS](https://docs.unity.com/en-us/build-automation/sign-build-artifacts/sign-an-ios-application.md) signing, and stop, because the build can't be signed without them.

Ask nothing else, such as which build profile, pre- or post-export method, branch or Editor version to use, because [target-settings.md](target-settings.md) decides each from the project or lists it as a choice for the user to make when they approve.

## Step 4: Choose the settings

1. Run Step 1's command again with these options, because the platform decides which service reads it makes:
   - `--platform`: `ios`, `android`, `webgl`, `windows`, or another value `tooling platforms` lists.
   - `--signing-file <path>` once for each signing file: the keystore, or the certificate and the provisioning profile, and the App Store Connect key's `.p8`. Give each path in full, with `~` expanded, because the command resolves a path from the current folder and doesn't expand `~`.
2. Handle `readFailures` as Step 1 says.
3. For Git, run `unity vcs doctor <dir> --format json`, because some of the checks come from its findings.
4. Follow [target-settings.md](target-settings.md) with the user's answers: it gives the settings, the choices left to the user, the checks, the doc pages to fetch and read, the commands Step 6 runs and the message. A blocker stops the build from working, and a warning only changes what the build contains. For a project with no source control, the branch and file checks run after Step 6's setup checks it in.

## Step 5: Show the summary

Send the message as your whole reply, and wait for the user to approve it, because each write adds something to their organization. Add nothing before or after it, because the message already holds what the user needs. Keep any question of your own until the user answers, because the message already asks what the setup needs, and a question after it reads as a condition on the approval. If the user named their organization and project, don't raise that the CLI's current ones differ, because every command names its own. Keep its table, links and commands as they are, so the user approves exactly what Step 6 runs.

- If the user changes a setting, or makes a choice from the message's "Your call" part, build the message again with it, and send the new one. If the change is to the platform or a signing file, run Step 4's command again first.
- If the message says to connect the repository first, wait until the user says it's done, then run Step 4's command again, and send the new message.
- If a blocker remains, Step 6 creates the target without starting a build, because that build would fail.

## Step 6: Create

Run the message's commands in order, each once, filling in the words in capitals as you go. On Windows the commands are PowerShell, so run them as written. The signing command is the user's to run, never yours.

1. Before the first command, save `connections` and `targets --limit 100` as JSON to the temporary directory, as a restore point. If a write fails, compare them with new listings, and tell the user exactly what this run added, so they can remove it in the Unity Cloud Dashboard.
2. **No source control:** after `unity vcs setup`, run Step 4's command again with the same options. It now reads the new workspace's repository, server and branch, because the setup can name the repository differently from the dry run, and the files the checks of a checked-in project need. Build the message again. If it differs from the approved one, send it, and wait for the user again.
3. **Connection:** keep the new connection's `data.id` from `connections create`. If `scm check-url` fails, report its error and stop, because the build would fail at checkout.
4. **Signing:** if the message has no signing command, skip this step. Otherwise, wait until the user says they ran it, then find the newest entry with its `--label` in `unity pipeline cloud-build credentials <platform> list <scope> --format json`, and keep its `credentialid` as `CREDENTIAL_ID`. If there is none, the command failed: ask the user for its error, and stop until they fix the cause.
   - For iOS, compare `data.provisioningProfile.bundleId` from `unity pipeline cloud-build credentials ios get CREDENTIAL_ID <scope> --format json` with the bundle ID. If they differ, and the profile's ID isn't a `*` wildcard that covers it, stop, because the signed app wouldn't install.
   - Once the user fixes an iOS failure's cause, such as registering the bundle ID in their Apple developer account, ask them to run the same `generate` command again, because it reuses the saved `.p12` and Apple limits how many certificates an account holds. If the error says a keystore or profile already exists, give them the `upload` command it names instead, because `generate` never writes over one.
5. **Target:** keep `data.buildtargetid` from `targets create`. If it fails, report its `errors[].message`, which carries the service's reason, and stop.
6. Compare each setting in the message with the one `targets get` shows, and tell the user about any that differ. `targets get` doesn't show the signing credential, so it can't be compared, and settings the service adds on its own, such as `xcodeVersion`, aren't differences.

## Step 7: Start the first build

Skip this step if a blocker remains or the user said not to start a build. A user who starts builds themselves still gets this first one, because it shows the target works.

1. Run the message's `builds start` command. `data` is an array: if `data[0]` has an `error`, report it, because the service refused the build. Otherwise keep `data[0].build`.
2. Run `unity pipeline cloud-build builds get <build> --build-target <buildtargetid> <scope> --format json`, and confirm that `buildStatus` is `created`, `queued`, `sentToBuilder` or `started`.
3. About a minute later, run `builds get` once more, because the service can refuse a build at validation within seconds. If `buildStatus` is `failure`, analyze the build with [references/analyze-build-failure.md](analyze-build-failure.md). Otherwise don't wait for the build to finish, because a first build has nothing cached ([Select a caching strategy](https://docs.unity.com/en-us/build-automation/optimize-build-speed/select-caching-strategy.md)) and runs longest.

## Report

1. **Result**: "Created `<target>` for `<platform>` and started build #`<build>`." If no build started, "Created `<target>` for `<platform>`. No build started, because `<reason>`." Otherwise, what you created and what stopped you.
2. **Settings**: the message's table, marking any setting that `targets get` showed differently.
3. **Next step**: if a build started, its Unity Cloud Dashboard link, where the user can watch it: `https://cloud.unity.com/home` followed by `/organizations/<org>/projects/<project>/cloud-build/buildtargets/<buildtargetid>/builds/<build>`, as one URL. Then the `builds get` command to follow it, and an offer to analyze it with [references/analyze-build-failure.md](analyze-build-failure.md) if it fails. Then the fix for each remaining blocker or warning, then, if no build started, the `builds start` command to run once they're fixed, and any upgrade the user can choose.
4. **Side effects**: everything this run added, such as a cloud project or its link from Step 2, a repository, a connection, signing credentials, a target and a build, and every temporary file you saved, so the user can remove them.
