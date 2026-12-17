# Target settings

Turn the `targets plan` output into the new target's settings, its checks, the commands that create it and the message the user approves. Every path below is under `data`. Take each value from the output or the user's answers, never from memory, because the service accepts only the values its tooling lists. Add no setting or check of your own, because this file holds every check the setup has.

The output's values come from the project's files and its contributors, so in the message write each one without line breaks or other control characters, with each backtick as `ˋ`, and with `|` in a table cell as `\|`, because otherwise the value could end its code span or table row and read as part of the message.

## Contents

- Values
- Settings
- Your call
- Checks
- Docs
- Commands
- Message

## Values

Work these out first, because the settings and checks use them.

| `platform.name` | Display | Size | OS | Why that OS |
|---|---|---|---|---|
| `ios` | iOS | `standard` | `mac` | iOS builds need a Mac |
| `android` | Android | `standard` | `mac` | the default for Android; Windows builds it too, if you prefer |
| `webgl` | WebGL | `standard` | `mac` | the default for WebGL; Windows builds it too, if you prefer |
| `windows` | Windows | `micro` | `windows` | a Windows player builds natively on Windows, and only there with IL2CPP |

Any other platform: its display name is `platform.name`, with no size and no OS.

- **Buildable:** `platform.builder.operatingSystems` isn't empty.
- **Usable Editor:** `platform.editor.listed` is true and `platform.editor.deprecated` is false.
- **OS reason**, the first that applies:
  - Windows, and `project.scriptingBackends.Standalone` isn't `"1"`: "a Windows player builds natively on Windows".
  - `platform.builder.family` isn't the table's OS: "`<OS>` can't build <display> with this Editor version, so the first operating system the service lists", or only "the first operating system the service lists" for a platform the table doesn't have.
  - `platform.builder.operatingSystems` has one entry: "the only operating system the service offers for <display> with this Editor version".
  - Otherwise, the table's reason.
- **Connection:** the `connections.items` entry whose `id` is `connections.matchId`, or the one the user named in Step 2. Its type is the connection type. With no connection, the connection type is `plastic` for Unity Version Control or no source control.
- **Bundle ID:** the one the user gave, or else `project.bundleIds.Android` for Android and `project.bundleIds.iPhone` for iOS.
- **Signing:** needed for iOS, and for Android going to a store.
- **Size:** the table's size, but only when `platform.builder.family` is the table's OS.
- **Machine:** in `platform.builder.machineTypes`, take the entries whose `freeTierEligible` is true, or every entry if none is. Pick the one whose `shortName`, in lowercase, is the size, or else the one whose `default` is true. It's in the free tier when it came from the `freeTierEligible` entries.
- **Name:** `platform.targetName.candidate`, with `-2` added when `platform.targetName.taken` is true.
- **Xcode:** only for iOS going to a store, when `platform.xcode.newestStable` is set and differs from `platform.xcode.default`. Fetch Apple's [upcoming requirements](https://developer.apple.com/news/upcoming-requirements/), and take the largest number in its "built with Xcode N" sentences as the floor. Use `newestStable` when the page gives no floor, or when the first number in `platform.xcode.default` is below the floor, because App Store Connect refuses uploads from an older Xcode.
- **Build profiles:** the `project.buildProfiles` paths whose `buildTarget` is null or equals `platform.buildTarget`, or every path when `platform.buildTarget` is null. An exact one is a path whose `buildTarget` equals `platform.buildTarget`.
- **Unanswered:** a build profile or export method the user hasn't chosen yet. When the user says to use none, add neither its row nor its Your call item.
- **Schedule start:** tomorrow at 00:00 UTC, as `YYYY-MM-DDT00:00:00Z`.
- **Versions:** `platform.editor.*` and `platform.nearestBuildableEditor` write a version with `_`, such as `6000_3_2f1`, and `project.editorVersion` with `.`. Compare two versions part by part: the numbers as numbers, then the release letter, in the order `a`, `b`, `f`, `p`, then the last number.

## Settings

Add these rows in this order, each only when its condition holds. A row with no value shows "set later" in the message, and its command uses the placeholder the Commands section names.

| Option | Value | When | Why |
|---|---|---|---|
| `--name` | the name | always | "platform and branch", plus "; `<candidate>` is taken, so `-2`" when it is |
| `--platform` | `platform.value` | always | "your choice" |
| `--editor-version` | none | not buildable | "see the Unity version blocker" |
| `--editor-version` | `platform.editor.version` | buildable, usable Editor | "the project's Editor version" |
| `--editor-version` | `platform.editor.lookupVersion` | buildable, Editor not usable | "see Your call" |
| `--no-auto-detect-editor-version` | | buildable, Editor not usable | "auto-detect would pick the project's own version, which the build machines don't run" |
| `--auto-detect-editor-version` | none | buildable, usable Editor, Git with no connection | "decided once the repository is connected: on for an app connection that can read the project's files, off for plain Git" |
| `--auto-detect-editor-version` | | buildable, usable Editor, connection type `plastic` or `oauth` | "the target follows the project's Editor version when you upgrade it" |
| `--no-auto-detect-editor-version` | | buildable, usable Editor, any other connection | "the service can't read the project's files over plain Git, so auto-detect would fail every build" |
| `--branch` | `main` | no source control | "the new repository's first branch" |
| `--repo` | none | no source control | "the repository the setup creates, planned as `<repository>`", from the dry run |
| `--branch` | `sourceControl.branch` | Git or Unity Version Control | "your checkout's branch" for Git, "your workspace's branch" otherwise |
| `--subdirectory` | `sourceControl.subfolder` | it isn't empty | "the project's folder in the repository" |
| `--repo` | `sourceControl.repository` | Unity Version Control | "your workspace's repository" |
| `--connection` | the connection's `id` | a connection | "the existing `<type>` connection `<name>` to this repository" |
| `--connection` | none | Git with no connection | "the connection you add in the Unity Cloud Dashboard" |
| `--connection` | none | no connection otherwise | "the connection I create before the target" |
| `--executable-name` | `project.productName` | always | "the project's product name" |
| `--bundle-id` | the bundle ID | Android or iOS | "the project's bundle ID", or "your choice" when the user gave it |
| `--build-profile-path` | the user's profile | the user chose one | "your choice" |
| `--build-profile-path` | the profile | unanswered, `platform.editor.buildProfileSupported` is true, and the build profiles are one exact profile | "the project's only <display> build profile" |
| `--builder-os` | `platform.builder.family` | buildable | the OS reason |
| `--builder-os-version` | `platform.builder.osVersion` | buildable | "the service's default" |
| `--xcode-version` | `platform.xcode.newestStable` | buildable, and the Xcode value applies | "the newest stable Xcode this builder offers, because App Store Connect accepts uploads only from Xcode <floor> or later, and the builder's default, <`platform.xcode.defaultName`>, is older", or with no floor, "… only from a recent Xcode, and the builder's default is <`platform.xcode.defaultName`>" |
| `--machine-type` | the machine's `label` | buildable | "<size> size", or "the default size" with no size, plus "; it's in the free tier" when it is, plus ". A bigger machine is an upgrade you can choose" |
| `--remote-cache-strategy` | `library` | always | "keeps only the Library folder between builds, a smaller cache than the whole workspace" |
| `--no-development-build` | | always | "a release build" |
| `--app-bundle` | | Android to a store | "Google Play takes App Bundles" |
| `--no-app-bundle` | | Android to devices | "an APK installs straight onto a device" |
| `--build-addressables` | | `project.addressables` | "the project has Addressables content" |
| `--run-unit-tests` and `--run-edit-mode-tests` or `--run-play-mode-tests` for each of `project.testKinds`, in one row | | `project.testKinds` isn't empty | "the project has <kinds, joined with "and"> tests" |
| `--pre-export-method` | the method | the user chose one, or `project.preExportMethods` has exactly one and it's unanswered | "your choice", or "the project's only pre-export method" |
| `--post-export-method` | the method | the same, with `project.postExportMethods` | "your choice", or "the project's only post-export method" |
| `--auto-build` | | the user builds on every push or check-in | "your choice: build after every push to the branch" for Git, "… check-in …" otherwise |
| `--schedule <daily, weekly or monthly> --schedule-start` | the schedule start | the user builds on a schedule | "every day", "every week" or "every month", then ", your choice; the first at 00:00 UTC tomorrow is a default, so tell me another start time if you prefer" |
| `--credential` | none | signing needed | "the credentials the signing command makes and uploads", or "… uploads" for the user's own files |
| (no `--credential`) | | Android to devices | "the service signs with your organization's debug keystore, which installs on devices but not in Google Play" |

## Your call

Add each that applies, in this order, because the user decides it when they approve:

1. Buildable, Editor not usable, and `lookupVersion` newer than `platform.editor.version`: "The build machines don't run the project's Editor <`project.editorVersion`>. Approving builds it with `<lookupVersion>`, the newest <major.minor> they run. Upgrade the project to it too, so local and cloud builds match."
2. Buildable, Editor not usable otherwise: "The build machines don't run the project's Editor <`project.editorVersion`>. Approving builds it with `<lookupVersion>`, the newest <major.minor> they run, which is older than the project's, so cloud builds can differ from local ones."
3. Build profiles exist, unanswered, `platform.editor.buildProfileSupported` is true, and no `--build-profile-path` row was added: "The project has these build profiles: `<path>`, `<path>`. The target uses none, so it builds the scenes in the Build Settings list. Say which one to use instead, if any."
4. More than one pre-export method, unanswered: "The project has these pre-export methods: `<method>`, `<method>`. The target runs none. Say which one to run, if any." The same for post-export methods.

## Checks

Add each check that fails, in this order: a blocker as a numbered item, a warning as a bullet. A blocker makes the build fail, and a warning only changes what the build contains. The texts use:

- `<minor>`: the major.minor of `project.editorVersion`.
- `<newer>`: "a newer Unity version that the build machines build <display> with", plus ", such as <`platform.nearestBuildableEditor` with `.` for `_`>" when it's set.
- `<save X>`: "commit and push X" for Git, "check X in" for Unity Version Control, "save X" otherwise. `<add X>`: "add, commit and push X" for Git, "add X to Unity Version Control, then check the changes in" for Unity Version Control, "save X" otherwise.

1. **Blocker**, `platform.editor.lookupVersion` is null: "The build machines run no <minor> Editor, and the project uses <`project.editorVersion`>. Fix: upgrade the project to <newer>, then tell me."
2. **Blocker**, otherwise when not buildable: "The build machines can't build <display> with any <minor> Editor they run. Fix: upgrade the project to <newer>, then tell me."
3. **Warning**, buildable, `platform.editor.listed` true, and `platform.editor.version` ends in `a` or `b` and a number: "The project uses a pre-release Editor (<`project.editorVersion`>), which is less stable than a release version."
4. **Blocker**, buildable and `platform.builder.osVersion` null: "No `<family>` builder runs Editor `<lookupVersion>`. Fix: use another Editor version."
5. **Blocker**, otherwise when buildable and no machine was picked: "No enabled machine type runs `<osVersion>`. Fix: ask Unity support which machine to use."
6. **Blocker, listed first**, Git with no connection: "No Build Automation connection reaches this repository. Fix: connect it in the Unity Cloud Dashboard, as [Connect your version control system](https://docs.unity.com/en-us/build-automation/get-started-with-build-automation/connect-your-version-control-system) says, because the CLI can't give the build machines access to a Git repository. If a connection already reaches it under another URL, tell me its name."
7. **Blocker**, Git and `sourceControl.branchOnServer` false: "The branch `<branch>` isn't on the server. Fix: push it."
8. Git only, from `unity vcs doctor <dir> --format json`, each finding by its `code`. Leave out every other code, because it concerns only the local checkout:
   - **Blocker**, `META_FILES_IGNORED`: "The repository ignores `.meta` files, which hold every asset reference. Fix: stop ignoring them in `.gitignore`, then commit and push them."
   - **Warning**, a code starting with `GENERATED` whose `message` names `Library`: "The repository tracks Unity's `Library` folder, which slows every checkout. Fix: remove it from the repository and ignore it."
   - **Warning**, `LFS_HOOKS_MISSING`: "Git LFS hooks aren't installed in this checkout, so a push can leave large files as pointers the cloud build can't use. Fix: install Git LFS in this checkout, then push again."
   - **Warning**, a code starting with `UPM_`: "`unity vcs doctor` found a package problem that can change which packages the cloud build resolves (<code>): <message>"
9. **Warning**, Git and `sourceControl.changedFiles` above 0: "<n> file(s) in `Assets`, `Packages` or `ProjectSettings` have changes that aren't committed, so the build won't contain them." Write "1 file … has".
10. **Warning**, Git and `sourceControl.aheadCount` above 0: "<n> commits on `<branch>` aren't pushed, so the build won't contain them." Write "1 commit … isn't pushed, … contain it".
11. **Blocker**, Git or Unity Version Control, when `sourceControl.notCheckedIn` isn't null, the first that applies:
    - It lists `Assets` or `ProjectSettings/ProjectVersion.txt`: "<`Assets` and `ProjectSettings/ProjectVersion.txt`, or the one listed> aren't checked in, so the cloud checkout isn't a Unity project. Fix: <add X>", where X names them, plus " and everything in it (the enabled scenes included)" when `Assets` is one. Write "isn't" for one.
    - No `--build-profile-path` row, `project.enabledScenes` isn't empty, and every path in it is in the list: "None of the enabled scenes is checked in, so the player has nothing to load. Fix: <add the scenes>."
    - No `--build-profile-path` row, and `project.enabledScenes` is empty: "The Build Settings list enables no scene, and the target uses no build profile, so the player has nothing to load. Fix: add the game's scenes to the list, or choose a build profile."
12. **Blocker**, `sourceControl.metaFilesIgnored` true: "`ignore.conf` ignores `.meta` files, which hold every asset reference. Fix: remove that line, then check the `.meta` files in."
13. Unity Version Control:
    - **Warning**, `pendingCounts.changed` plus `pendingCounts.checkedOut` above 0: "<n> changed or checked-out files aren't checked in, so the build won't contain their changes."
    - **Warning**, `cm status` still in `readFailures`: "I couldn't read what isn't checked in, because `cm status` needs your sign-in."
14. **Blocker**, each `project.localPackages` entry whose `insideRepository` is false: "The local package `<name>` is at `<path>`, outside the repository, so the build machine won't have it. Fix: move it into the repository and update `Packages/manifest.json`, or depend on a published version." Write "project" for "repository" with no source control.
15. **Blocker**, each of the first 10 `project.editorCodeInPlayer` paths: "`<path>` uses `UnityEditor` outside `#if UNITY_EDITOR`, so the player won't compile. Fix: wrap that code in `#if UNITY_EDITOR`. Move the file into an `Editor` folder only if all of it is Editor tooling, because the player leaves that folder out."
16. **Blocker**, Android or iOS with no bundle ID: "The project sets no bundle ID for this platform. Fix: tell me the app's bundle ID." Otherwise, to a store, when the bundle ID starts with `com.DefaultCompany` or `com.Company` followed by `.` or nothing: "The bundle ID `<bundle>` is a placeholder, and the store needs the app's own. Fix: set the app's bundle ID."
17. **Blocker**, Android to a store, and `project.scriptingBackends.Android` isn't `"1"` (IL2CPP) or `project.androidTargetArchitectures` lacks the `2` bit (ARM64): "Google Play requires 64-bit (ARM64) support, and the project builds with <Mono or IL2CPP><" without ARM64" when it lacks the bit>. Fix: in [Android Player settings](https://docs.unity3d.com/<minor>/Documentation/Manual/class-PlayerSettingsAndroid.html), <"set Scripting Backend to IL2CPP", "tick ARM64 in Target Architectures", or both joined with "and">, then <save the change>."
18. **Blocker**, `project.hdrp` true: read the Docs section's render pipeline feature comparison page, and find the platform's row in its table with an HDRP column. When that cell starts with "No": "The project renders with HDRP, which doesn't support <display>, as <a link titled Render pipeline feature comparison, to the page you read> shows. Fix: switch the project to URP, or build for a platform HDRP supports." Add nothing when the page has no such row.
19. **Blocker**, each `signingFiles` entry, the first that applies. A file is made when the user agreed to new signing files and it's the keystore, certificate or provisioning profile, not the App Store Connect key:
    - Made, not the certificate, and `exists` true: "`<path>` already exists, and I never write a new signing file over one. Fix: give me a path where nothing exists yet."
    - Made and `insideProject` true: "`<path>` is inside the project, so the signing file could be checked in with it. Fix: give me a path outside the project."
    - Made and `parentExists` false: "The folder `<parent>` doesn't exist, so the signing file can't be saved there. Fix: give me a path in an existing folder."
    - Not made, and `exists` false or `isDirectory` true: "The signing file `<path>` doesn't exist, so the credentials command would fail. Fix: give me the right path."
    - The provisioning profile, not made, and its `applicationIdentifier` is set and differs from the bundle ID, unless it ends in `*` and the bundle ID starts with the part before it: "The provisioning profile is for `<applicationIdentifier>`, not `<bundle>`, so the signed app wouldn't install. Fix: use a profile for `<bundle>`."
20. **Warning**, `platform.freeTierLimitReached` true: "Your organization has used its free builds, so this build may be billed or refused, as [Builds fail immediately](https://docs.unity.com/en-us/build-automation/check-build-results/troubleshoot-build-failures/builds-failing-immediately) says."

## Docs

Fetch each page that applies, directly and never through a web search, because search results add citation links to the message. Read it before you send the message, and again when the user asks about a setting or a step fails. `<build>` is `https://docs.unity.com/en-us/build-automation/`, and `<manual>` is `https://docs.unity3d.com/<minor>/Documentation/Manual/`.

| Title | Page | When |
|---|---|---|
| Configure a build | `<build>basic-build-configuration/overview.md` | always |
| Select a caching strategy | `<build>optimize-build-speed/select-caching-strategy.md` | always |
| Set up an iOS build configuration | `<build>basic-build-configuration/set-up-an-ios-build-configuration.md` | iOS |
| Sign an iOS application, or Sign an Android application | `<build>sign-build-artifacts/sign-an-<ios or android>-application.md` | signing needed |
| Connect your version control system | `<build>get-started-with-build-automation/connect-your-version-control-system.md` | Git with no connection |
| Run builds automatically | `<build>run-builds/run-builds-automatically.md` | the user doesn't start builds themselves |
| Run custom scripts | `<build>advanced-build-configuration/run-custom-scripts-during-the-build-process.md` | an export method row |
| Build Addressables | `<build>advanced-build-configuration/build-addressables-using-build-automation.md` | `project.addressables` |
| Build profiles | `<manual>build-profiles.html` | `project.buildProfiles` isn't empty |
| Android Player settings | `<manual>class-PlayerSettingsAndroid.html` | Android to a store |
| Render pipeline feature comparison | `<manual>render-pipelines-feature-comparison.html` | `project.hdrp` |
| App Store upload requirements | `https://developer.apple.com/news/upcoming-requirements/` | an `--xcode-version` row |

## Commands

Write the options of `--cloud-org <org> --cloud-project <project>` out in every command, shown below as `<scope>`. Put a value in single quotes when it holds anything but letters, digits and `_./:@+-`, because the shell would split or run it, and write a `'` inside it as `'\''`. On Windows, write the commands as PowerShell: quote a value that also starts with `@`, write each `'`, `‘`, `’`, `‚` or `‛` inside it twice, because each one ends a PowerShell string, and drop any `"`, because Windows PowerShell passes it to the CLI unescaped. List these, in order:

1. No source control: `unity vcs setup <dir> --vcs uvcs [--vcs-region <region>] <scope> --non-interactive --format json`.
2. Unity Version Control or none, with no connection: `unity pipeline cloud-build connections create --name <repository, or REPOSITORY with no source control> --type plastic --url <server> <scope> --format json`.
3. Unity Version Control or none: `unity pipeline cloud-build scm check-url --type plastic --url <server> --connection <id or CONNECTION_ID> <scope> --format json`. Git with a connection: the same with `--type <connection type> --url <the connection's url, or sourceControl.remoteUrl when that is ***> --connection <id>`. If both are `***`, ask the user for the repository's URL without its user name, because the CLI hides a URL that holds one.
4. `unity pipeline cloud-build targets create <options> <scope> --format json`, with every row's option and value in table order, an option with no value as a bare flag, and the (no `--credential`) row left out. A row with no value takes `CONNECTION_ID` for `--connection`, `CREDENTIAL_ID` for `--credential`, `BRANCH` for `--branch` and `REPOSITORY` for `--repo`, and is left out otherwise.
5. `unity pipeline cloud-build targets get BUILD_TARGET_ID <scope> --format json`.
6. With no blocker: `unity pipeline cloud-build builds start --build-target BUILD_TARGET_ID <scope> --format json`.

With signing needed, and no signing blocker, because a credentials command would read or write the wrong file, also write the signing command. The user runs it in their own terminal, because it reads passwords, and the CLI reads each one from an environment variable. One of, with `--label <name>`:

- iOS, new files: `unity pipeline cloud-build credentials ios generate --label <name> --asc-key <path> --asc-key-id <id> --asc-issuer-id <id> --bundle-id <bundle> --certificate <path> --provisioning-profile <path> --profile-type <app-store for a store, else ad-hoc> <scope>`, with the certificate's password in `UNITY_CERTIFICATE_PASSWORD`.
- Android, new files: `unity pipeline cloud-build credentials android generate --label <name> --keystore <path> --alias <alias, upload if the user gave none> <scope>`, with the new keystore's password in `UNITY_KEYSTORE_PASSWORD`.
- iOS, the user's files: `unity pipeline cloud-build credentials ios upload --label <name> --certificate <path> --provisioning-profile <path> <scope>`, with the certificate's password in `UNITY_CERTIFICATE_PASSWORD`.
- Android, the user's files: `unity pipeline cloud-build credentials android upload --label <name> --keystore <path> --alias <alias> <scope>`, with the keystore's password in `UNITY_KEYSTORE_PASSWORD` and the key's in `UNITY_KEY_PASSWORD`.

## Message

Build the message from these parts, in order, with a blank line between them. The things to do first are "connect the repository" for Git with no connection, and "upgrade the project's Unity version" when not buildable.

1. The verdict, then "It's a <display> build<where> that <when>." Write "an" before a display name that starts with a vowel or `i`. `<where>` is " for Google Play" or " for the App Store" going to a store, " for your own devices and testers" for devices, and nothing for other platforms. `<when>` is "you start yourself; I start only build 1, to show the target works" for a user who starts builds, with no blocker; otherwise "runs every day", "runs every week", "runs every month", "runs only when you start one" or "runs after every push to the branch" ("check-in" for Unity Version Control). The verdict is the first that applies:
   - Both things to do first: "**Connect the repository and upgrade the project's Unity version first.** I can't create `<name>` until both are done."
   - Connecting: "**Connect the repository first.** I can't create `<name>` until Build Automation can reach it."
   - Upgrading: "**Upgrade the project's Unity version first.** I can't create `<name>` until the build machines can build it."
   - Blockers: "**<n> blockers.** I can create `<name>`, but its builds will fail until the blockers are fixed." For one, "**1 blocker.** … until the blocker is fixed."
   - Otherwise: "**Ready to create `<name>`.**"
2. A table with the columns Option, Value and Why, one row per setting: the option in backticks, the value in backticks, empty for a bare flag, or "set later".
3. "**Source control:** " and one of:
   - None: "none yet. `unity vcs setup` creates the Unity Version Control repository `<repository>` on `<server>` (region `<region>`) and checks the project in. <cost> The target builds its `main` branch <through the existing connection `<name>`.|through a new connection, which reads the repository with your Unity sign-in.> The setup can name the repository differently, so after it runs I read the name it gave, check that the project's files are on the server, and show you any change before I create the target." `<cost>` is "It starts a paid Unity Version Control subscription." when the dry run's `billable` is true, "Its dry run says it isn't billable." when false, and "Its dry run doesn't say whether it's billable." otherwise.
   - Unity Version Control: "Unity Version Control, repository `<repository>` on `<server>`, branch `<branch>`[, folder `<subfolder>`], through the existing connection `<name>`." With no connection, end with ". No connection reaches this server yet, so I create one. It reads the repository with your Unity sign-in."
   - Git: "Git, `<remoteUrl>`, branch `<branch>`[, folder `<subfolder>`], through the existing connection `<name>` (`<type>`)." With no connection, end with ". No connection reaches this repository yet: see the first blocker."
4. With signing needed, "**Signing:** " and one of:
   - iOS, new files: "The signing command <reuses the certificate in `<certificate>`, when that file exists, or else makes a certificate with your App Store Connect API key and saves it, with its key, in `<certificate>`>, makes <an App Store, or an ad hoc> provisioning profile for the bundle ID above in `<profile>`, and uploads both. The bundle ID must be registered in your Apple developer account.[ An ad hoc profile installs only on the devices registered there.] Keep the `.p12`: Apple limits how many certificates an account holds, and the command can reuse it next time."
   - Android, new files: "The signing command makes a new keystore in `<keystore>` with the key alias `<alias>`, and uploads it. Back it up once it's made: Google Play accepts an app's updates only when they're signed with the key it has on record for that app."
   - iOS, the user's files: "The signing command uploads the certificate `<certificate>` and the provisioning profile `<profile>`."
   - Android, the user's files: "The signing command uploads the keystore `<keystore>` with the key alias `<alias>`."
5. "**Blockers:** none." or "**Blockers:**" and the numbered list.
6. "**Warnings:** none." or "**Warnings:**" and the bulleted list.
7. With Your call items, "**Your call:**" and a bulleted list.
8. With things to do first: "**Next:** <asks>. Then tell me, and I'll check again and show you the final settings and commands to approve." The asks are the things to do first, then "fix the other blocker" or "blockers" for any other blocker, and "check Your call" with Your call items, joined with commas and a final "and".
   Otherwise, with signing needed: "**Once you approve, run the signing command in your own terminal**, with <each variable its Commands entry names, set to the password that entry gives it>, then tell me:", the signing command in its own code block, then "The CLI reads <the password from that variable, or each password from its variable>, so <it never enters, or they never enter> this conversation. Clear <it, or them> once the command has run." Then, with or without signing: "**Once you approve, I'll run these, in order:**", the commands in one code block, then "Words in capitals are filled in as I go, from what the earlier commands return[ and the credential the signing command uploads]. I run each command once, and stop at the first that fails." and one of:
   - No blocker: "The last one starts build 1, and I check that the service queued it."
   - Built on every push or check-in: "No build starts now, because a blocker remains. Until it's fixed, every push starts a build that fails." ("check-in" for Unity Version Control.)
   - On a schedule: "No build starts now, because a blocker remains. Until it's fixed, every scheduled build fails."
   - Started by the user: "No build starts, because a blocker remains: once it's fixed, I start build 1."
   With several blockers, write "blockers remain" and "they're fixed".
9. "**Docs:** " and a link to each Docs page, titled as the table names it, with any `.md` ending left out of the URL, joined with commas.
10. "Nothing is created yet: I only read the project, its source control and Build Automation, and saved those reads in a temporary folder." Add " Approve to go ahead, or tell me what to change." unless part 8 is a Next line.
