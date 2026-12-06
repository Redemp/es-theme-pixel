# Game layouts

Both presentations are available in one theme. **Artwork is the default** in both HD and 240p. Choose the active display's **Game Layout** in Theme Configuration. The other display's saved choice is retained independently.

| View | Artwork | Metadata |
| --- | --- | --- |
| System views | Existing five designs | Unchanged |
| Basic / Grid games | Existing designs | Unchanged |
| Detailed / Video games | Larger preview and scrolling information card | Smaller preview, fixed fields and separate description |

Metadata displays genre, players, developer, publisher, full release date, last-played date, play count and five-star rating. Missing or invalid dates display the frontend's **Unknown** value; they do not invent a date. Empty game metadata retains the fixed field positions, with the platform description available in the description panel. A marquee or wheel image is used when present, otherwise the game title is displayed.

Descriptions pause for approximately five seconds, then scroll slowly. Long field values scroll horizontally within their own row. Game-selection fonts remain independent of layout preferences; metadata retains Pixel's original typeface. The compact Metadata design uses five game rows and puts the description below the list to keep 320×240 text legible. The HD layout keeps the full-height list and places descriptions beneath the fixed fields.

## 240p examples

Artwork (existing default):

![240p Artwork](images/240p-artwork.png)

Optional Metadata:

![240p Metadata](images/240p-metadata.png)

## HD examples

Artwork (existing default):

![HD Artwork](images/hd-artwork.png)

Optional Metadata:

![HD Metadata](images/hd-metadata.png)

Examples are native frontend captures with sample game data. Original Pixel and Pixel Metadata are both Rookervik designs; see [credits](../CREDITS.md). The Metadata panels and theme implementation are new Batocera work and preserve the original Pixel artwork.
