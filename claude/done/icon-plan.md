# Icon plan

## Decisions

- **Design:** `icons/icon.svg` is the main source: a black pawn struck through in blue
  (`#1976d2`) on a solid white rounded tile. The developer approved it at 128 px.
- **Why a solid tile:** a black pawn on a transparent background would nearly disappear on a
  dark toolbar.
- **Pawn:** adapted from the cburnett set by Colin M.L. Burnett, GPLv2 or later, used under
  GPLv3, which AGPLv3 section 13 allows combining with this project. Credited in the SVG and in
  the README, since PNGs do not carry the comment.
- **PNGs:** Chrome does not accept SVG for manifest icons, so 16, 32, 48 and 128 px PNGs are
  exported from the SVG and committed.
- **Export:** a local page draws the SVG on a canvas and downloads the PNGs. Nothing to install,
  and no request leaves the browser. The SVG is chosen with a file picker, because Chrome does
  not let a page opened from disk export an image it loaded by path.

## Steps

1. Replace `icons/preview.html` with `icons/export.html`: the same light and dark preview, plus a
   file picker and one download link per size. It is committed, so the PNGs can be regenerated
   whenever the SVG changes. The extension never loads it.
2. The developer opens the page, picks `icons/icon.svg` and saves `icon-16.png`, `icon-32.png`,
   `icon-48.png` and `icon-128.png` in `icons/`.
3. `manifest.json`: add the entry below and raise the version to `0.1.1`. This comes after step 2
   because Chrome may refuse to load an extension whose icon files are missing.

   ```json
   "icons": {
     "16": "icons/icon-16.png",
     "32": "icons/icon-32.png",
     "48": "icons/icon-48.png",
     "128": "icons/icon-128.png"
   }
   ```

4. `README.md`: credit the pawn in the License section.
5. `claude/TODO.md`: add the icon work.

## Small sizes

In the Chrome toolbar, the 16 px export of `icons/icon.svg` was an unreadable smudge. The 16 and
32 px PNGs are therefore exported from `icons/icon-small.svg`, with a stockier pawn and a thinner
strike; 48 and 128 px still come from `icons/icon.svg`. `icons/icon.svg` is the main design:
change it first, then carry the change over to `icons/icon-small.svg` by hand.

## Manual test

1. Reload the extension in `chrome://extensions`: no errors, and the icon shows on its card.
2. The icon is recognizable in the extensions menu and, when pinned, in the toolbar, with both
   light and dark Chrome themes.
3. Captured pieces and the score are still hidden on a Chess.com game page.

**Result:** the extension loads without errors, and the developer approved the icon on its card
and in the toolbar with a light theme. The dark theme and the Chess.com page (3) were not
reported as checked; the stylesheet did not change.
