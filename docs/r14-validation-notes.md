# Validation

Clock and Grid preview, 6 December 2026.

- 100 final native Grid cases cover Automatic and all 49 manual sizes from 1×1 through 7×7 at 320×240 and 1280×720. 10699 scrolling samples check the inner artwork boundary and the frame pixels, including corners: 0 sampled artwork overflows and 0 frame overpaints. Portrait, landscape and extreme aspect ratios are included. The original issue was reproduced separately before the fixes.
- 29 final status cases produced 174 captures, covering Artwork and Metadata, five system views, all four game views, navigation, menus, enlarged/12-hour clocks and settings on/off. Wi-Fi uses one native status component. Native battery and controller support are retained; this host has no physical battery.
- 4 live theme-switch checks cover Pixel → another theme without clock styling → Pixel, with Show Clock enabled and disabled, at both resolutions. The legacy clock label does not leave the next theme hidden.
- 15 focused cases cover wide Basic/Grid header logos, enlarged 12-hour clocks, per-system Grid overrides, missing-image fallbacks, 1080p, a 16:10 display and explicit compact activation at a larger size. The final compact header-width amendment was checked separately; the matrix's height-limited logos and all Grid body geometry remain unchanged.
- The target-display tester confirmed that the clock appears when Show Clock is enabled and disappears when disabled. The latest foreground Grid frame still requires target-display confirmation; earlier patches improved but did not fully resolve the reported border peeking.
- All 238 original image/font assets are byte-identical. Relative to Revision 13, runtime changes are limited to three existing XML files and three new UI SVGs. Both layout choices, font settings and pinned stock Carbon system coverage are retained.

These are local offscreen frontend checks using synthetic game data. They establish the tested rendering behavior, rather than physical-display overscan or emulator/game compatibility. Archive CRC, safe paths, byte equality and fresh native loading are checked separately after packaging.

See [Grid motion](r14-grid-validation.json), [status](r14-status-validation.json), [theme switching](r14-switch-validation.json), [edge cases](r14-edges-validation.json), [header follow-up](r14-header-validation.json), [assets and paths](r14-static-validation.json), and [the earlier Metadata layout checks](r13-validation-notes.md). Original authors and reused artwork sources remain in [CREDITS.md](../CREDITS.md).
