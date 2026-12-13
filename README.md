# Tower of Desire

2D horizontal Tower Defense game for Android built in **Unity 6000.6.7f1**.

## Features
- **3 Worlds & 9 Levels:** Naruto (Leaf Village), One Piece (Pirate Island), Bleach (Soul Society)
- **Hero Towers:** Fast Attack, Area/Armor Break, and Control/Slow with upgrades and target priority switching
- **Boss AI State Machine:** Madara, Doflamingo, and Aizen with phase transitions (`Moving → Warning → Casting → Active`)
- **3 Languages:** Русский, Қазақша, English
- **Android Ready:** 60–120 FPS unlocked, Google AdMob test ads (banner, interstitial, rewarded second chance)
- **Privacy Policy:** https://towerofdesire.onrender.com/

## How to Run
1. Open the project in **Unity 6000.6.7f1**.
2. Open `Assets/Scenes/Prototype.unity` and press **Play**.
3. To build Android APK: **Tower of Desire → Build Android APK (Unlocked FPS)**.

## Team & Responsibilities
| Member | Role | Branch / PR |
|---|---|---|
| **YepAndTeam** | Enemies + AI (spawning, route movement, HP bar HUD, boss abilities & audio) | `Enemy-AI` ([PR #1](https://github.com/YepAndTeam/towerofdespaire/pull/1)) |
| **Samedovadov** | Towers + Controls (tower system, interaction HUD, tower resources) | `tower` ([PR #2](https://github.com/YepAndTeam/towerofdespaire/pull/2)) |
| **JetstreamSss** | Levels + Maps + Music (three maps, scenes, background music) | `map-start-music` ([PR #3](https://github.com/YepAndTeam/towerofdespaire/pull/3)) |
| **Ramazan-droid-student** | UI + Ads + Core + Config (main menu, HUD, localization, saves, AdMob, Unity config) | `ui-ads-core` ([PR #4](https://github.com/YepAndTeam/towerofdespaire/pull/4)) |
