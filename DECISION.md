# Main Menu, Progress Reset & Ads Integration Decision
(Tolenbai Ramazan)
## Scope of Contribution
My contribution to the **Tower of Desire** project focuses on the main menu architecture, campaign progress management, and mobile monetization via Google AdMob:

* **Main Menu & Navigation (`CampaignMenus.cs`, `CampaignHud.cs`):**
  * Implemented the multi-page IMGUI menu flow (`MenuPage` states: Title Screen, World Selection for *Naruto*, *One Piece*, and *Bleach*, and Level Selection grid with boss previews and completion badges).
  * Built responsive scaling (`MobileHudLayout`) with `Screen.safeArea` support, custom pixel-art styling, audio volume sliders, language switching (RU / KZ / EN), and Android back-button (`Escape`) modal handling.
* **Campaign Progress & Reset System (`PrototypeGame.cs`, `CampaignHud.cs`):**
  * Implemented persistent level progression tracking via `PlayerPrefs` (`ToD.Completed.<Theme>`).
  * Added a full progress reset flow with a confirmation modal (`ResetCampaignProgress()`), clearing completion keys across all three worlds while preserving user audio and language preferences.
* **Ads & Second Chance Integration (`SecondChance.cs`, `RewardBridge.java`):**
  * Integrated Google AdMob test units through a custom JNI bridge (`AndroidAds` -> `com.towerofdesire.ads.RewardBridge`) safely isolated for Android builds.
  * Implemented adaptive bottom banners (`SetBanner`) with dynamic viewport offset calculation so UI buttons are never overlapped.
  * Added interstitial ads on menu transitions and defeat screens, as well as a token-verified Rewarded Ad ("Second Chance" / `Rescue` state machine) granting `+2` lives once per level upon mob defeat.

## Technical Challenges & Decisions
* **Android Ads & JNI Synchronization:** Integrating AdMob into a pure IMGUI-based Unity loop was the most challenging part of the task. Because Android ad callbacks run asynchronously on the native UI thread, I designed a polling queue (`AndroidAds.Poll()`) paired with single-use `Guid` tokens (`adToken`) and a 25-second timeout to prevent race conditions, duplicate rewards, or stale callbacks after restarting a level.
* **Editor Compatibility:** Wrapped all JNI calls in `#if UNITY_ANDROID && !UNITY_EDITOR` directives and added a local simulation test (`TestRescueEvents()`) so teammates can develop and test the game on Windows/macOS without native Android crashes.
