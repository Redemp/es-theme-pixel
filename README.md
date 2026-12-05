# Pixel for Batocera

A rewrite of Pixel for the [Batocera fork of EmulationStation](https://github.com/batocera-linux/batocera-emulationstation), with Carbon-style folder organization and HD and 240p layouts. Pixel's isometric hardware artwork and bevelled frames are retained.

The original Pixel theme and artwork are by **Eric Hettervik (Rookervik)**, with video support by **Nismo**. Additional hand-drawn PS3, Wii U and Nintendo 3DS artwork is credited to **[u/precursormar's Reddit release](https://www.reddit.com/r/emulation/comments/8tlyty/ive_updated_emulationstations_pixel_theme_by/)**. See [CREDITS.md](CREDITS.md) for all contributors, artwork provenance and preserved source/license notices.

## Installation

Copy the complete `es-theme-pixel` folder to `/userdata/themes/`, then restart EmulationStation and select it in **User Interface Settings → Theme Set**. Keep any existing Pixel installation backed up separately.

In **Theme Configuration → 240p**, **Automatic** selects the compact layout at 320×240. **Enabled** lets you select it explicitly. The standard layout is used automatically at other resolutions.

## Views and options

- System views: Horizontal, Vertical, Wheel, Grid and Text List.
- Game views: Basic, Detailed, Video and Grid.
- Help Icons: Letters, Colorful, Positions, Xbox, PlayStation, 6 Buttons and 8 Buttons.
- 240p Game Font: A (Ubuntu Condensed), B (SF Pixelate Regular), C (Pixel Operator Regular, default), or D (Pixel Operator Bold).
- HD Game Font: A (Original Pixel, default), B (Ubuntu Condensed), C (SF Pixelate Regular), D (Pixel Operator Regular), or E (Pixel Operator Bold). A preserves the original HD font and spacing. B–E use consistent twelve-row game lists; A and C share the SF Pixelate face.
- The font option for the active layout appears in Theme Configuration. HD and 240p preferences are saved independently and change only game lists and the selected Grid title. Metadata keeps its original font. Some names are shortened in settings rows.
- CRT Artwork: Twin TV (default), Beige TV, Colour Bars, Broadcast Monitor or Wood Cabinet. This chooser appears when the CRT platform is selected; each choice changes its television sprite and logo in both HD and 240p.
- Clock and network indicators follow the corresponding EmulationStation settings.

The 240p layouts provide readable text and help badges, bounded artwork, fixed status indicators and a scrolling full system name. Detailed and video views show the selected game's or tool's description and available metadata in a scrolling information card. Pixel's platform-information card is retained when the entry has no metadata. Missing game images use the system's hardware illustration. Video shares Detailed's layout, as in the original theme, and plays available video clips in the preview panel; entries without video retain their image preview.

## Artwork and system coverage

All 238 original image/font assets are preserved byte for byte. Existing sprites are shared by HD and 240p layouts. Additional artwork is reused from credited Pixel extensions, and 60 new hardware/category illustrations fill the remaining gaps. New illustrations were generated with the built-in ImageGen tool using hardware photographs and Pixel's original sprites as references, then reviewed and exported on a small pixel grid.

Coverage includes the 272 entries in the pinned Batocera system catalog and the stock Carbon theme's additional aliases and categories: 546 catalog/reference theme IDs. These include shared hardware families, arcade categories and collections. They are not 546 unique hardware drawings. Missing brand artwork uses a text wordmark in Pixel's own typeface; the manifest identifies these separately.

See [system coverage](docs/system-coverage.md), [artwork credits](CREDITS.md), [source revisions](docs/sources.json), [generation prompts](docs/artwork-prompts.json) and [validation](docs/VALIDATION.md).

## Preview

The 240p examples below are native frontend captures enlarged 2× with nearest-neighbour scaling.

![240p horizontal system view](docs/images/240p-horizontal.png)

![240p system grid](docs/images/240p-grid.png)

![240p detailed view with missing-media fallback](docs/images/240p-detailed.png)

![HD system view](docs/images/hd-horizontal.png)

## Organization

`theme.xml` is the entry point. `layouts/` holds per-system variables; `views/` holds shared game and system views; `subsets/` holds configuration choices; `art/` holds consoles, logos, backgrounds, fonts, buttons and icons. The compact overrides are in `240p-layout.xml` and `240p-320x240.xml`. Original alternate assets remain under the appropriate `art/*/variants/` folder.

See [build history](docs/CHANGELOG.md) and the [current pre-PR checks](docs/VALIDATION.md).
