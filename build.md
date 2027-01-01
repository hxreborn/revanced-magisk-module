YouTube: 21.40.166  
Patches: 152 applied, 9 not applied  
Not applied: Change installer source, Clone app, Disable Play Store updates, MicroG support, Network proxy, Open shared links, Override certificate pinning, Shorts seekbar position, Spoof signature  
New, applied: Customize feed video menu order  

> Requires Zygisk
  
Patches: MorpheApp/patches-2.9.0-dev.9.mpp  
[Changelog](https://github.com/MorpheApp/morphe-patches/releases/tag/v2.9.0-dev.9)

CLI: MorpheApp/morphe-desktop-2.9.0-all.jar    
  
## [2.9.0-dev.9](https://github.com/MorpheApp/morphe-patches/compare/v2.9.0-dev.8...v2.9.0-dev.9) (2027-01-01)

### ✨ New Features

* **Reddit - Settings:** Add live previews and more look settings ([#7381](https://github.com/MorpheApp/morphe-patches/issues/7381)) ([8734de8](https://github.com/MorpheApp/morphe-patches/commit/8734de8c36ff73268a05d0bc040ee1f9139a8e9a))
* **Reddit:** Add `Customize search bar` patch ([#7384](https://github.com/MorpheApp/morphe-patches/issues/7384)) ([e0093ff](https://github.com/MorpheApp/morphe-patches/commit/e0093ffcfed34f1549d039074a46bc5f17d8b738))
* **Reddit:** Add `Hide For You search suggestions` patch ([#7395](https://github.com/MorpheApp/morphe-patches/issues/7395)) ([70b76d4](https://github.com/MorpheApp/morphe-patches/commit/70b76d47a13177a2f3d5d738ffac8dffa81ce2da))
* **YouTube - Casting:** Cast the audio of videos to speakers, and play at the selected speed ([#7386](https://github.com/MorpheApp/morphe-patches/issues/7386)) ([ac0f430](https://github.com/MorpheApp/morphe-patches/commit/ac0f430f2c3a3d759a4052b23ae0a772d3d6af56))
* **YouTube - Navigation bar:** Add "Hide Messages button" setting ([#7364](https://github.com/MorpheApp/morphe-patches/issues/7364)) ([2045f4c](https://github.com/MorpheApp/morphe-patches/commit/2045f4cb5b1f12630fa6aeed15aeb7242f18d94c))
* **YouTube - Playback speed:** Add "Show remaining time" setting ([#7379](https://github.com/MorpheApp/morphe-patches/issues/7379)) ([41f7f74](https://github.com/MorpheApp/morphe-patches/commit/41f7f747f593c6659cddb43f022b01a4005eecaa))
* **YouTube:** Customize feed video flyout menu order ([#7338](https://github.com/MorpheApp/morphe-patches/issues/7338)) ([18741f2](https://github.com/MorpheApp/morphe-patches/commit/18741f2dce50f642e2602170c6bb1d4583902655))

### 🐛 Bug Fixes

* **Reddit - Customize navigation bar:** Keep toasts above the floating navigation bar ([#7409](https://github.com/MorpheApp/morphe-patches/issues/7409)) ([f2d13c0](https://github.com/MorpheApp/morphe-patches/commit/f2d13c09b36b55a932a4b750f54fd30273c3465c))
* **Reddit - Post quick buttons:** Resume downloads after media access is granted ([#7402](https://github.com/MorpheApp/morphe-patches/issues/7402)) ([e328084](https://github.com/MorpheApp/morphe-patches/commit/e3280840d0536eedab7b0ba3355af88722aa4fc0))
* **Reddit - Post quick buttons:** Run actions when `Open system share sheet` is enabled ([#7401](https://github.com/MorpheApp/morphe-patches/issues/7401)) ([18b6934](https://github.com/MorpheApp/morphe-patches/commit/18b693487cf4c0e63f05d57550de4c0a51ae1c6e))
* **YouTube - Hide ads:** Movies of the Primetime channels with the "Try now" badge are not hidden in the feed ([#7293](https://github.com/MorpheApp/morphe-patches/issues/7293)) ([cb75785](https://github.com/MorpheApp/morphe-patches/commit/cb7578543177a456d146bc1987e740c57ec71166))
* **YouTube - Hide layout components:** Shelf of members-only videos is not hidden in the home feed ([#7358](https://github.com/MorpheApp/morphe-patches/issues/7358)) ([68ab999](https://github.com/MorpheApp/morphe-patches/commit/68ab9990710064cade705c3592357ddcacc29159))
* **YouTube - Navigation bar:** Messages button with the "CHAT" icon is not hidden ([#7364](https://github.com/MorpheApp/morphe-patches/issues/7364)) ([0554ca3](https://github.com/MorpheApp/morphe-patches/commit/0554ca393fa8d805b158f247c60ad967c5f85ca1))
* **YouTube - Playback buffer:** Buffer size is not used with MicroG stream spoofing ([#7407](https://github.com/MorpheApp/morphe-patches/issues/7407)) ([41cf72f](https://github.com/MorpheApp/morphe-patches/commit/41cf72fc0b696c53149aaefd0c340992895682ee))
* **YouTube - Queue:** Videos with the same title in a shelf replace each other in the Morphe queue ([#7399](https://github.com/MorpheApp/morphe-patches/issues/7399)) ([adb61df](https://github.com/MorpheApp/morphe-patches/commit/adb61dfdefe0f3a7c6a23df28aa74997ce949b21))
* **YouTube - Video action bar layout:** Like icon is not shown with the classic layouts if the server sends an animation for it ([#7398](https://github.com/MorpheApp/morphe-patches/issues/7398)) ([5bc4d96](https://github.com/MorpheApp/morphe-patches/commit/5bc4d963ff8ff7454439a34a60e49133b700db01))
* **YouTube:** Tapping a download notification shows the current video instead of the downloads page ([#7388](https://github.com/MorpheApp/morphe-patches/issues/7388)) ([4551d3e](https://github.com/MorpheApp/morphe-patches/commit/4551d3eb333474c4b437ffe87c257b853ec30f7e))
* **YouTube:** Tapping a notification while in picture-in-picture shows the current video instead of the page of the notification ([#7388](https://github.com/MorpheApp/morphe-patches/issues/7388)) ([60097c8](https://github.com/MorpheApp/morphe-patches/commit/60097c86e082036be8abc6334216b0901a20ab65))

