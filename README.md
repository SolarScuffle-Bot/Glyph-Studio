# Glyph Studio

Offline browser-based script digitization and font text rendering. The entire app is contained in `index.html`: open it directly in a compatible browser, or host it as a static page. No server, network OCR, external models, or reference-image lookup database is required.

## Digitize a script

1. Paste, drop or upload an image. Automatic layout analysis and vectorization run first.
2. Review the font and character mappings. Download the TTF or use it in the text editor.
3. Expand **Guide recognition** if the guesses need correction. Draw boxes or freehand outlines around glyphs, printed labels, or both. Labels are recognized locally. Paired hints can extend to similar rows. Disable **Extend paired hints** for precise manual corrections; enable **Only hinted glyphs** to discard unmarked automatic guesses.
4. Use Select to move a region or drag its corners to resize. Enter edits the selected mapping; Tab advances between hints. Undo, redo, delete and clear hints are available. Shortcuts: V (select), B (box), D (draw), G (glyph), L (label), Ctrl+Z (undo), Ctrl+Shift+Z (redo), Delete (remove selected hint).

## Text editor

Upload multiple TTF, OTF, WOFF or WOFF2 files and select a font. Font collections depend on browser support. PNG exports retain transparency.

Formatting: `#` through `######` headings; `-#` mini header; `**bold**`, `*italic*`, `__underline__`, `~~strike~~`; `[red]text[/]` or `[#b35b35]text[/]` inline color. Use the toolbar to insert syntax or a Markdown pipe table. Existing `[color=#hex]...[/color]` tags remain supported.

## Status

The parser is heuristic and model-assisted, not a perfect general document recognizer. Hints and manual overrides are part of the normal correction workflow. Processing time depends on sheet complexity and hardware. All analysis and editing run locally; worker and clipboard support depend on browser permissions. If direct image copying is blocked, use the PNG export or the right-click copy fallback.

## Hosting

For GitHub Pages, select **Settings → Pages → Deploy from a branch → main / (root)**. The app can also be used by opening `index.html` without hosting.
