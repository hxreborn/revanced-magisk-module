YouTube: 21.35.448  
Patches: 139 applied, 8 not applied  
Not applied: Change installer source, Clone app, Disable Play Store updates, GmsCore support, Network proxy, Open shared links, Override certificate pinning, Spoof signature  
New, applied: Hide music playlists  

> Requires Zygisk
  
Patches: MorpheApp/patches-2.7.0-dev.4.mpp  
[Changelog](https://github.com/MorpheApp/morphe-patches/releases/tag/v2.7.0-dev.4)

CLI: MorpheApp/morphe-desktop-2.7.0-all.jar    
  
## [2.7.0-dev.4](https://github.com/MorpheApp/morphe-patches/compare/v2.7.0-dev.3...v2.7.0-dev.4) (2026-12-16)

### ✨ New Features

* **Reddit:** Add `Hide viewed posts` patch ([#6493](https://github.com/MorpheApp/morphe-patches/issues/6493)) ([6ffdbde](https://github.com/MorpheApp/morphe-patches/commit/6ffdbdee795b9e42540fd11afbb70bf4f5552ef0))
* **YouTube - Feed card layout:** Remove the card layouts ([b8a2704](https://github.com/MorpheApp/morphe-patches/commit/b8a270460a2827c3efd44b9d882ffd73225bbeec))
* **YouTube:** Add search to the Save to playlist menu and a Hide music playlists patch ([#6056](https://github.com/MorpheApp/morphe-patches/issues/6056)) ([197f5be](https://github.com/MorpheApp/morphe-patches/commit/197f5beb968f32a3d75c18586df9fd5ef9a74746))

### 🐛 Bug Fixes

* **YouTube - Ambient mode:** Feed cards drawn again under the watch page stay opaque in part after the player is minimized ([b65c0cf](https://github.com/MorpheApp/morphe-patches/commit/b65c0cf88a81400fe422475b1f549e47ff41a4ea))
* **YouTube - Force original audio:** 60 fps videos stutter after returning from faster playback to 1x ([#6512](https://github.com/MorpheApp/morphe-patches/issues/6512)) ([cfa966c](https://github.com/MorpheApp/morphe-patches/commit/cfa966c0daa45f5e64f06c09856f98c081c05ec6))
* **YouTube - Restore original titles:** Shorts shelf titles stay on the loading placeholder on 21.49+ ([2da1539](https://github.com/MorpheApp/morphe-patches/commit/2da15394b8019f0d9c6b5d9a5cd032aec2f89e2e))
* **YouTube - Spoof video streams:** Preserve playbackStartConfig from app player config ([#6510](https://github.com/MorpheApp/morphe-patches/issues/6510)) ([8a71666](https://github.com/MorpheApp/morphe-patches/commit/8a71666b15e1490513810e20edf497cac86c2c3a))
* **YouTube - Voice over translation:** Prevent late Edge speech from starting while paused ([#6517](https://github.com/MorpheApp/morphe-patches/issues/6517)) ([0d712c4](https://github.com/MorpheApp/morphe-patches/commit/0d712c490bcf99507d7c28600854b424520cac56))
* **YouTube / YouTube Music - Glass menus:** Sheets dragged on Samsung devices lose their blur ([6415755](https://github.com/MorpheApp/morphe-patches/commit/64157550660a818dc801eba16fbbac8ef9fc239a))
* **YouTube / YouTube Music - Video effects:** Effects make HDR videos too saturated ([2bd4774](https://github.com/MorpheApp/morphe-patches/commit/2bd4774575fe5ff19c3e637ce6a4d0b29fc92175))
* **YouTube Music - Apple Music player:** Show the thumbnail properly after reopening the player & Animated artwork ([#6522](https://github.com/MorpheApp/morphe-patches/issues/6522)) ([59d0758](https://github.com/MorpheApp/morphe-patches/commit/59d07588c5125e4a0db958d88143d12cb24eeed9))
* **YouTube:** First row of the subscriptions feed is under the filter bar on tablets ([0574a22](https://github.com/MorpheApp/morphe-patches/commit/0574a22a58c24c3fb257460e9cf50d477fee73f2))
* **YouTube:** Navigation bar shows the default buttons until the home feed loads on 21.31 - 21.35 ([02cb70f](https://github.com/MorpheApp/morphe-patches/commit/02cb70f9fc2d0c56b816b4a8d91853f7fabbe19e))

