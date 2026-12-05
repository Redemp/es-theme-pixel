# Validation

Pre-PR audit, 5 December 2026.

- All 238 original image/font assets remain byte-identical after relocation.
- All 546 catalog/reference IDs have case-correct layouts, logos and hardware artwork. Coverage matches the pinned current stock Carbon revision; localized/white Carbon logo variants are not separate platforms.
- All XML, SVG, PNG and font assets parse/decode. Literal and per-system paths, documentation links, subset choices and author notices are checked.
- 53 fresh native rendering cases produced 248 planned captures. They cover five system views, four game views, HD/240p, all seven help-icon profiles, slide/fade transitions, held/reversed navigation, settings and explicit 240p activation on larger displays.
- A further 6 native checks produced 42 captures and 100 sampled video-startup frames, with no sampled overflow. Metadata remained still until approximately five seconds and retained its slow scrolling speed in Detailed and Video in both layouts.
- Empty, invalid, date-only, description-only and complete metadata entries were checked in Detailed and Video in both layouts. Missing dates do not invent a 1970 date; valid dates show their release year. The five-second metadata delay and 200 ms scroll interval are retained.
- All runtime images and fonts are unchanged from Revision 11. The changes are limited to the theme entry comment, compact scaling variables, metadata expressions and grid artwork fallback handling.

Original authors and reused artwork sources are listed in [CREDITS.md](../CREDITS.md), with preserved readmes and license notices in [credits](credits/). This is a rewrite for the Batocera fork of EmulationStation, organized like stock Carbon.

These are local offscreen frontend checks using synthetic game data. They do not establish physical-display overscan, game launching or emulator compatibility. The installed archive is checked separately for CRC integrity, traversal-safe paths, byte equality with the working tree and fresh native loading.

See [fresh native results](r12-validation.json), [video and timing checks](r12-video-validation.json), [asset/path/credit checks](r12-static-validation.json), [font preference checks](r9-validation.json) and [HD count placement](r11-validation.json).
