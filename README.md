# FontLoaderSub

OpenType font loader for subtitles (ASS/SSA), inspired by [CryptWizard's FontLoader](https://bitbucket.org/cryptw/fontloader).

Instead of font files, drag-and-drop ASS/SSA subtitles and it will load corresponding font files in its directory.

## Usage

1. Move `FontLoaderSub.exe` to the root of font directory;
1. Drag-and-drop subtitles `*.ass` (or folders) onto `FontLoaderSub.exe`.

## UI

* Line 1: requested fonts from subtitles;
* Line 2: stats for font collection;
* `OK`: minimize;
* `Menu`: rebuild font cache (rescan), export loaded fonts, or view help/shortcuts;
* `Close`, Esc key, Alt+F4: unload fonts and exit.

## Note

* In order to work with huge font collections, font cache `fc-subs.db` will be built for fast lookup.
* Optional `fc-ignore.txt` in the font directory can be used to ignore specific font paths (one path suffix per line).
* Accepts ASS/SSA files under 64MB (supports UTF-8 / UTF-16 LE / UTF-16 BE with BOM, BOM-less UTF-8, and system ANSI codepage fallback).
* Windows 7 (or later) required.
