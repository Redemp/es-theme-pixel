# Validation

Optional-layout preview, 6 December 2026.

- 46 native layout cases produced 372 captures. They include before/after Artwork comparisons, Basic/Grid isolation, both display modes, all five system views, Detailed/Video fields and fallbacks, live layout switching, independent saved font preferences, scaled fonts and explicitly enabled compact layouts.
- 1140 sampled video frames cover standard, wide and portrait previews; 0 sampled frames escape the new viewport. Description scrolling is checked separately in Detailed and Video in both display modes.
- 29 final status cases produced 174 captures, covering both layouts, five system views, all four game views, navigation, menus, clock/network visibility and controller activity settings. Wi-Fi uses the native status component once. Controller activity and native battery support are preserved. This host has no battery, so battery behavior is established by the retained native component configuration and frontend source rather than simulated battery hardware.
- All 238 original image/font assets remain byte-identical. No runtime asset was removed. New layout assets are separate XML/SVG files. Existing runtime changes are limited to the two conditional layout includes, native status styling and HD clock alignment.
- The default Artwork body and unaffected Basic/Grid bodies compare pixel-identically outside the separate status/help regions. New layout fields are checked for valid, missing and invalid dates, empty data, long values, selection changes and restoration.

These are local offscreen frontend checks using synthetic game data. They do not establish physical-display overscan, game launching or emulator compatibility. Target-display review of both layout choices remains part of this preview. The archive is checked separately for safe paths, CRC integrity, byte equality and fresh native loading.

See [layout checks](r13-layout-validation.json), [status checks](r13-status-validation.json) and [the earlier full catalog/asset audit](r12-validation-notes.md). The previous 546-ID stock Carbon coverage and original artwork provenance are unchanged by the layout addition.
