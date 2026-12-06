# Validation

Grid selection preview, 6 December 2026.

- 20 before/after native cases produced 240 captures and 3973 scrolling samples. They cover 1×1, 1×2, 1×3, 4×4 and 7×7 at 320×240 and 1280×720, with forward, reverse and held navigation.
- The reported selection fault was reproduced in both resolutions: the animated background/outline crossed neighbouring cards, partly covering their media and losing visible edges. The corrected in-viewport transitions have zero sampled selection-line pixels inside card interiors and zero changed artwork pixels. These checks go beyond the earlier outer-viewport test.
- The corrected runs include 1986 sampled scrolling frames with 0 artwork overflows. The existing foreground frame and viewport geometry are unchanged.
- Six settled selections in each corrected case compare pixel-identically with the previous layout below the live status region. The HD 1×1 comparison waits for cold artwork loading before capturing.
- Only the game Grid animation property changes in two XML files. The compact override explicitly sets the same value. All images, fonts, the clock/status implementation and original artwork are byte-identical to Revision 14. The original-asset audit still preserves all 238 files and the pinned stock Carbon coverage.
- The target-display tester confirmed the 1×1 viewport correction, the 1×2/1×3 selection-border correction, and Show Clock enabled/disabled behavior on 320×240 hardware. HD rendering was checked locally.

These are local offscreen frontend tests with synthetic game data. Archive CRC, safe extraction, byte equality and native loading of the packaged theme are checked separately after packaging. Earlier Metadata, status, font and viewport results remain available as historical coverage.

See [selection and motion checks](r15-selection-validation.json), [asset/path audit](r15-static-validation.json), and [earlier viewport/status validation](r14-validation-notes.md). Authors and artwork sources remain in [CREDITS.md](../CREDITS.md).
