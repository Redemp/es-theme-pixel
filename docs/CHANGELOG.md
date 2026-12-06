# Local build history

Revision 2 closes the extra Carbon console-name gaps and adds four further aliases. See [additional mappings](additional-artwork.json), [new illustrations](images/r2-additions.png) and [native checks](r2-validation.json).

Revision 3 records the direct hand-drawn artwork credits for PS3, Wii U and Nintendo 3DS after checking the author's two download archives. Artwork and layouts are unchanged from Revision 2. See the [review](handdrawn-review.md).

Revision 4 fixes full-screen 240p menu backgrounds, widens and lowers the horizontal carousel frame, fills the small legacy game-count slot using Pixel's existing texture, and restores game/tool descriptions and metadata. These background and horizontal geometry changes apply only to 240p; all original PNG/font assets are preserved.

![Revision 4 native 240p examples](images/r4-views.png)

Revision 5 disables the frontend's default video startup bump, which briefly enlarged the preview beyond its frame. Still previews and playing videos retain the same positions, fitted sizes and aspect ratios in both HD and 240p. The still-to-video crossfade remains enabled. See [startup checks](r5-validation.json).

Revision 6 adds an explicit clipping rectangle for both the still snapshot and playing video. This guards the separate handoff overlap shown in a ShareX recording, which the Revision 5 bump-only fix did not resolve on the target device. Metadata now pauses for eight seconds, then scrolls at about five native pixels per second in HD and 240p. `autoScrollSpeed` is a millisecond interval; the previous value of 12 caused roughly 83 pixels per second. See [measured scrolling and viewport checks](r6-validation.json).

Revision 7 uses the frontend's built-in Ubuntu Condensed font for 240p game-selection text. Basic, Detailed and Video lists use a nominal 16px face with compact 20px rows; Grid uses the same readable face for the selected title. Metadata, system-selection labels and the standard HD typography retain Pixel's original font. No new font file is bundled.

![Original and clearer 240p game-selection text](images/r7-game-selection.png)

Revision 8 adds **Theme Configuration → 240p Game Font** with the four reviewed choices A–D. **C: Pixel Operator Regular** is the default. It is listed first so a new installation uses C automatically; A, B and D remain selectable. The font applies to Basic, Detailed and Video game lists and the selected Grid title in 240p. Metadata, system-selection typography and normal HD views retain their existing fonts. The two new Pixel Operator files include the author's CC0 license.

![Four selectable 240p game fonts](images/r8-game-fonts.png)

Revision 9 adds **Theme Configuration → HD Game Font** with five choices A–E. **A: Original Pixel** keeps the original SF Pixelate typography as the HD default; B is Ubuntu Condensed, C is SF Pixelate, D is Pixel Operator Regular and E is Pixel Operator Bold. The alternative HD profiles use twelve-row game lists. Each layout remembers its own font choice. **240p still defaults to C: Pixel Operator Regular**. Metadata and original artwork are unchanged.

![Five HD game-font choices](images/r9-hd-fonts.png)

Revision 10 fills the unused lower count inset in HD using Pixel's existing matching texture. The working game-count text remains visible in its current position. Both original background PNGs are preserved unchanged, and the established 240p appearance is retained.

Revision 11 restores the HD game count to the original inset at normal text scaling. Enlarged text keeps the roomier position above it, with the matching background fill. This also follows the frontend's automatic scaling at lower resolutions. The 240p count layout and original background PNGs are unchanged.

Metadata now pauses for **five seconds** before scrolling in both HD and 240p, including Detailed and Video views. Scrolling speed remains unchanged at approximately five native pixels per second.

![HD count placement and enlarged-text fallback](images/r11-hd-count.png)

Revision 12 corrects automatic font/menu compensation when the 240p layout is explicitly enabled on larger displays. Undated entries now retain the system-information fallback, and dated entries show their validated release year consistently across frontend date-binding formats. The metadata reading pause remains five seconds. Documentation identifies this as a Batocera EmulationStation rewrite and preserves the original authors' credits and source notices.

Revision 13 preview adds optional HD and 240p Metadata layouts for Detailed and Video, inspired by Rookervik's Pixel Metadata presentation. Artwork stays the default; all original artwork/fonts and other view designs are retained. New fixed fields include full release and last-played dates, play count and graphical ratings, alongside a separate description and marquee/title fallback. HD and 240p layout preferences are independent, as are existing game-font preferences. The status display uses the frontend's single Wi-Fi/battery component, removing duplicate Wi-Fi icons; the HD clock is moved inside the frame's clear area.

Revision 14 preview uses the native theme clock, controlled by Show Clock, with a transparent legacy clock label that does not carry hidden state into another theme. Game Grid outer padding becomes a viewport inset; explicit pixel padding avoids the legacy normalized-padding fault. Square opaque cards, a visible selection border and a foreground viewport frame protect the border during scrolling. Wide 240p Basic/Grid header logos have a reserved status gutter. All original images and fonts remain unchanged.

Revision 15 preview keeps the Grid selection outline on its own card while changing entries. This fixes disappearing or partly covered selection edges in narrow layouts, including 1×2 and 1×3. The confirmed 1×1 viewport fix, settled layout, clock, fonts, original artwork and both game-layout choices are retained. The explicit Batocera `animateSelection` property replaces the older `animate` alias in game Grid settings. No frontend source change is required.
