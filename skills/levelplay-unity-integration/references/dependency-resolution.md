# LevelPlay Native Dependency Resolution

Detailed guidance for Step 4 of the workflow. LevelPlay requires native Android and iOS libraries that Unity's package manager alone doesn't handle; a dependency manager bridges this gap. Read this when resolving native dependencies, when the project has no dependency manager, or when diagnosing Gradle (Android) or iOS build failures. For details on EDM, see the [External Dependency Manager documentation](https://docs.unity3d.com/Packages/com.unity.external-dependency-manager@latest).

## Contents
- [Which dependency manager applies](#which-dependency-manager-applies)
- [Resolve on Android](#resolve-on-android)
- [Resolve on iOS](#resolve-on-ios)
- [Older setups with MDR](#older-setups-with-mdr)
- [Verification](#verification)
- [Android API 33+ Requirement](#android-api-33-requirement)

## Which dependency manager applies

Read the installed package version from `Packages/packages-lock.json`, then:

- **Package 9.7.0 or later on Unity 2022.3 or later:** the package installs Unity's External Dependency Manager (EDM) automatically. Nothing to install. In batch mode the package does not install it, so ask the user to open the Editor once.
- **The project already uses MDR or EDM4U:** both still work but are no longer maintained. After the package updates to 9.7.0 or later, a **Change Dependency Manager?** dialog offers to switch to EDM. Do not decide for the user; tell them the choice. **Use Unity's External Dependency Manager** switches. **Close** keeps the current manager. To switch later, use **Assets > External Dependency Manager > Change To Unity's EDM**. EDM doesn't import the previous manager's resolver settings, so after a switch they should check **Edit > Project Settings > External Dependency Manager**.
- **Another package installed EDM4U (for example Firebase):** keep EDM4U until that package moves to EDM.
- **Package earlier than 9.7.0, or Unity older than 2022.3:** see "Older setups with MDR".

Whichever dependency resolver the project uses, the steps below apply; only the menu name changes.

## Resolve on Android

Go to **Assets > External Dependency Manager > Android Resolver > Resolve**. For MDR, the menu is **Assets > Mobile Dependency Resolver > Android Resolver > Resolve**. Run it after each change in **Ads Mediation > Network Manager**. If unsure, try building first; if the build fails, resolve manually.

EDM turns on the Custom Main Gradle Template, Custom Gradle Properties Template, and Custom Gradle Settings Template itself.

## Resolve on iOS

With EDM, iOS dependencies resolve during the build with Swift Package Manager first, and CocoaPods only for packages that have no Swift equivalent. EDM installs the CocoaPods tools itself unless Unity runs in batch mode. If that has not happened, run **Assets > External Dependency Manager > iOS Resolver > Install CocoaPods**. With MDR or EDM4U, run **Install Cocoapods** (MDR) or **Install CocoaPods** (EDM) under that manager's **iOS Resolver** menu.

If an iOS build quits unexpectedly at launch or shows no ads and the project uses Swift Package Manager, read the "iOS app quits unexpectedly at launch or shows no ads with Swift Package Manager" entry on the [Unity troubleshooting page](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/troubleshooting.md).

Ask: "Have you run the dependency resolution for your target platform(s)?" If targeting both Android and iOS, complete both before proceeding.

## Older setups with MDR

Package earlier than 9.7.0, or Unity older than 2022.3:

1. If the prompt to import Mobile Dependency Resolver has not appeared after installation, restart the Editor. If it still doesn't appear, the project might already have a dependency manager (look in **Assets** for **Mobile Dependency Resolver**, **External Dependency Manager**, or **EDM4U**).
2. Click **Import** on the prompt. Android resolves on build (MDR is included with package 8.10.0 or later). On iOS, run **Assets > Mobile Dependency Resolver > iOS Resolver > Install Cocoapods**.
3. For older package versions, enable the Custom Main Gradle Template: **Edit > Project Settings > Player > Android > Publishing Settings > Custom Main Gradle Template**.

If the user prefers EDM4U, point them to its documentation.

## Verification

- **Android:** Gradle dependencies in `Assets/Plugins/Android/`.
- **iOS:** Podfile references or a CocoaPods confirmation in the console (CocoaPods projects only).

If resolution fails, check the console for the specific error and see `references/troubleshooting.md`.

## Android API 33+ Requirement

If targeting Android API level 33 or higher, declare the AD_ID permission in AndroidManifest.xml:

```xml
<uses-permission android:name="com.google.android.gms.permission.AD_ID"/>
```

This permission is required for advertising ID access on Android 13+.

**If you skip this step and target Android API 33+:** advertising ID access will fail on Android 13+ devices.
