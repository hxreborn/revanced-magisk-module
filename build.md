YouTube: 21.35.448  
Patches: 143 applied, 8 not applied  
Not applied: Change installer source, Clone app, Disable Play Store updates, GmsCore support, Network proxy, Open shared links, Override certificate pinning, Spoof signature  

> Requires Zygisk
  
Patches: MorpheApp/patches-2.7.0-dev.9.mpp  
[Changelog](https://github.com/MorpheApp/morphe-patches/releases/tag/v2.7.0-dev.9)

CLI: MorpheApp/morphe-desktop-2.8.0-all.jar    
  
## [2.7.0-dev.9](https://github.com/MorpheApp/morphe-patches/compare/v2.7.0-dev.8...v2.7.0-dev.9) (2026-12-20)

### ✨ New Features

* **Reddit:** Add `Change start page` patch ([#6744](https://github.com/MorpheApp/morphe-patches/issues/6744)) ([be01bee](https://github.com/MorpheApp/morphe-patches/commit/be01bee832fe78cc0f097aa870cd1e0db9524723))
* **YouTube - Captions:** Allow disabling the patch or using the Android caption style ([#6678](https://github.com/MorpheApp/morphe-patches/issues/6678)) ([1ff54a5](https://github.com/MorpheApp/morphe-patches/commit/1ff54a52ce3e29f8f088bc6cbe5cceca5625f74e))
* **YouTube - Hide layout components:** Remove the deprecated "Hide preview comment" setting of the video player ([74e5340](https://github.com/MorpheApp/morphe-patches/commit/74e534099eed5325469bca45853c8723cc9e69f9))
* **YouTube - Replay slower button:** Allow hiding the button without disabling swipe to replay ([#6738](https://github.com/MorpheApp/morphe-patches/issues/6738)) ([889a0e0](https://github.com/MorpheApp/morphe-patches/commit/889a0e08596862089ceb795eb9548eb2e2259c67))
* **YouTube - Spoof video streams:** Expose TV_DASH as a selectable spoof streaming client ([#6764](https://github.com/MorpheApp/morphe-patches/issues/6764)) ([4f5980a](https://github.com/MorpheApp/morphe-patches/commit/4f5980a44cf4063d5a0654ccc4859915d1aeb414))
* **YouTube Music - Navigation bar:** Add `Restore Samples tab` option ([#6755](https://github.com/MorpheApp/morphe-patches/issues/6755)) ([7005a2f](https://github.com/MorpheApp/morphe-patches/commit/7005a2f4b2b8d8ebd6e050b373fbe5ce0a2b02e7))
* **YouTube Music - Third-party lyrics:** Auto-fetch lyrics on download and separate from cache ([#6700](https://github.com/MorpheApp/morphe-patches/issues/6700)) ([4649339](https://github.com/MorpheApp/morphe-patches/commit/4649339336dddffc7ef9d9eea5fd2e83a3aa832d))

### 🐛 Bug Fixes

* **Reddit:** Add experimental support for `2026.51.0` ([#6721](https://github.com/MorpheApp/morphe-patches/issues/6721)) ([626bb58](https://github.com/MorpheApp/morphe-patches/commit/626bb58c70b48e46a557c11a185cc3ba027c4da4))
* solved CI compilation error ([a087566](https://github.com/MorpheApp/morphe-patches/commit/a0875668b929998840e443ac42637a05110c77b0))
* **Spoof video stream:** Only decompress SABR bodies of rewritten clients ([#6670](https://github.com/MorpheApp/morphe-patches/issues/6670)) ([a17f8b5](https://github.com/MorpheApp/morphe-patches/commit/a17f8b5ebdf99cb0170e8bffeac4ccff14bb5289))
* **YouTube - Channel search:** Avoid UI freeze on large sorted results ([#6747](https://github.com/MorpheApp/morphe-patches/issues/6747)) ([1597fec](https://github.com/MorpheApp/morphe-patches/commit/1597fecfb34e6c4604fa4d46b0e6ff5f2122fe0a))
* **YouTube - Force RenderNext:** Drag to reorder Watch later videos ([#6732](https://github.com/MorpheApp/morphe-patches/issues/6732)) ([6dd473a](https://github.com/MorpheApp/morphe-patches/commit/6dd473af2bf739669e9cb39dd3659da5eea6876d))
* **YouTube - Force RenderNext:** Return YouTube Dislike was not showing the dislikes of the player, the glass duration badge did not move with a swiped video, the preview comment was not hidden, and the description had a dark band above 'Show more' ([9373ccb](https://github.com/MorpheApp/morphe-patches/commit/9373ccb252d5049d901abf918e698b05e7020fd2))
* **YouTube - Fullscreen playlist panel:** Playlists do not open on tablets ([#6748](https://github.com/MorpheApp/morphe-patches/issues/6748)) ([ddaeed4](https://github.com/MorpheApp/morphe-patches/commit/ddaeed4cf8ceb38ffed20285c220434734393569))
* **YouTube - Interface ambient colors:** The status bar is transparent while a playlist slides in ([c6860da](https://github.com/MorpheApp/morphe-patches/commit/c6860daa568c8e0ad684b1aee5bba97f2aed0561))
* **YouTube - Spoof video stream:** Retry visible stale website session page ([#6740](https://github.com/MorpheApp/morphe-patches/issues/6740)) ([19d5fde](https://github.com/MorpheApp/morphe-patches/commit/19d5fde79cd3b45bf41c4f7a3a339e9cbb0c3bb3))
* **YouTube Music - Manual song replacement:** Prevent crash when opening Liked Music ([#6771](https://github.com/MorpheApp/morphe-patches/issues/6771)) ([fb1af9a](https://github.com/MorpheApp/morphe-patches/commit/fb1af9ab783f70d6804715a93e1f697d942d4335))
* **YouTube Music - Player view count:** Keep the count in place and show it in right to left layouts ([#6733](https://github.com/MorpheApp/morphe-patches/issues/6733)) ([af8f937](https://github.com/MorpheApp/morphe-patches/commit/af8f937b5c1b3596ef5587dc49d33445e808290a))

### 🚀 Updated App Support

* **YouTube Music:** Add experimental support for `9.51.51` ([33220c4](https://github.com/MorpheApp/morphe-patches/commit/33220c42d841e94b80c54ee815b5ec1cec238fae))

