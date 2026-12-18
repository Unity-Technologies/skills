# LevelPlay components path

Read this when the user chooses LevelPlay components in Step 7 (package 9.6.0 or later). You guide the user through the Unity Editor steps. Do not edit scene or prefab files yourself. You write only small scripts: the reward script, for an interstitial a level-end script, and, if the user chose them, one script for the privacy and ATT calls, one for the Test Suite lines, and, if the user answered Yes or Not sure to the ILRD question, one that logs impression data. Call the numbered items below Editor steps, never Step N, because Step 7, 8 and 9 are the skill's own steps.

Read [Get started with LevelPlay components](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/get-started-components.md) for the exact steps and [LevelPlay component reference](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/component-reference.md) for property names.

On this path the components don't log "LevelPlay SDK initialized successfully", so skip the Play check at the end of Step 7 and the initialization checkpoint at the start of Step 9. Entering Play mode (editor step 6 below) is the check: the ad loads, mock ads show, and the **Console** has no errors. If the ad does not load or the **Console** shows an error, read the error and see `references/troubleshooting.md`.

## Before the walkthrough

1. Confirm the App Key for each platform (Step 5). The Ad Unit IDs come after Step 8.
2. Run Step 6.5 as written. Components change only where the privacy calls go (see "Privacy and ATT before initialization").

## Walkthrough, part 1 (Step 7)

Give one editor step at a time and wait for the user to confirm:

1. Open the scene where the game starts.
2. Select **GameObject > Monetization > LevelPlay SDK**. In the **Inspector**, enter the Android App Key, the iOS App Key, or both.

After editor step 2, follow "Privacy and ATT before initialization" below, then do Step 8 as written and get the Ad Unit IDs for the approved formats.

## Walkthrough, part 2 (Step 9)

Continue the numbering, one editor step at a time:

3. Select **GameObject > Monetization > Rewarded Ad (LevelPlay)**, or the Interstitial or Banner item for the formats the user chooses. In the **Inspector**, enter the Ad Unit ID for each platform the user targets, and the **Bid Floor** only if the user gave a value in Step 9.
4. Show each ad at its approved Step 8 moment:
   - **Rewarded, from a button:** add an entry to the button's **On Click ()** list, drag in the ad GameObject, and select **ShowAd ()**. To show the button only when an ad is ready, follow "Show a rewarded ad button only when an ad is available" in [Show and hide ads during gameplay](https://docs.unity.com/en-us/grow/levelplay/sdk/unity/manage-components.md).
   - **Interstitial at a level end or a restart:** do not call **ShowAd ()** from the button, because a scene load ends the ad. Write the small script from "Show an interstitial ad from a script" on that page, with the game's own next step in place of `LoadNextLevel()`. It shows the ad only when one is ready and the placement isn't capped, and runs the next step when the ad closes or when no ad is ready. If Step 8 approved a time gap or a run count, add that check to the script as well, and run the next step whenever a check skips the ad. Tell the user to attach it, drag in the Interstitial GameObject, and point the Restart button's **On Click ()** at the script's `FinishLevel ()`.
5. Rewarded only: connect the reward script below to **On Ad Rewarded**. Never connect it to **On Ad Closed**.
6. Enter Play mode. The ad loads automatically, and mock ads show in the Editor.

A scene holds one **LevelPlay SDK** GameObject, and ads reload automatically.

## Reward script

Write a small MonoBehaviour for the user's game with a public method that takes `(LevelPlayAdInfo adInfo, LevelPlayReward reward)` and grants the reward through the game's own currency code. Use the `CoinWallet.GrantReward` example in the docs page as the shape. Tell the user to add an entry to **On Ad Rewarded**, drag in the GameObject that has the script, and pick the method from the **Dynamic** section.

## Privacy and ATT before initialization

Privacy settings and Test Suite metadata must run before the SDK initializes. Two options, both from the docs:

- Keep **Initialize On Start** on, and write the chosen calls in `Awake()` of a script in the same scene.
- Turn **Initialize On Start** off on the **LevelPlay SDK** component, run the calls, then call `Initialize()` on the component, for example after the player answers a consent dialog.

On iOS, ATT must finish before initialization, so use the second option and call `Initialize()` after the ATT result (see `references/ios-setup.md`). Write only the calls the user chooses in Step 6.5.

## Impression-level revenue

Use **On Ad Impression Data Ready** on each ad component. Do not use the deprecated global `LevelPlay.OnImpressionDataReady`. If the user answered Yes or Not sure to the ILRD question in Step 7, write a small script with a method that takes `LevelPlayImpressionData` and logs it, as in the logging example in `references/ilrd-api.md`, and connect it to **On Ad Impression Data Ready**. Read `references/ilrd-api.md` for analytics forwarding only if the user asks to send the data to an analytics platform.

## Test

Mock ads run in Play mode on an Android or iOS build target. Continue with Step 10, with two changes for this path. The Test Suite lines go in a script in the same scene, because this path has no `LevelPlayInitializer.cs`. Call `LevelPlay.SetMetaData("is_test_suite", "enable");` before the component initializes, as in "Privacy and ATT before initialization". Call `LevelPlay.LaunchTestSuite();` from a `LevelPlay.OnInitSuccess` handler, and never call `LevelPlay.Init()` again.
