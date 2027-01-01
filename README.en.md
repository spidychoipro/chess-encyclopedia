[한국어](README.md) · **English**

# Chess Encyclopedia

A dictionary-style website for looking up chess terms, tactics, mate patterns, openings, endgames, strategy and pawn structures, rules, and people and events, in Korean and English.

**Site:** https://spidychoipro.github.io/chess-encyclopedia/

## Features

- 721 full entries in 8 categories (Terms & Concepts, Tactics, Mate Patterns, Openings, Endgames, Strategy & Pawn Structures, Rules & Special Moves, People & Events)
- 3,865 ECO openings searchable by name, ECO code (e.g. `B90`), or move sequence (e.g. `e4 c5`)
- Search works in both Korean and English, including Korean initial-consonant (choseong) search and aliases/nicknames. A typo with no results suggests the nearest entries
- Korean/English toggle, seven themes (Light, Dark, Dracula, Sepia, High contrast, Ocean, Burgundy — the favicon follows the theme) and four text sizes (stored only in your browser), contents/index sidebar, entry of the day, chess birthday of the day (shown only on that date), random entry (`#random`), recently viewed entries and a full saved-entries view (`#saved`, stored only in your browser)
- 70 board diagrams (21 animated move sequences where the movement is the concept) and 31 person photos
- No trackers or external fonts; only person photos load from Wikimedia Commons

## Running locally

The whole site is a single `index.html` with no build step. Open it directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Structure

- `index.html` — the entire site (markup, styles, data, and search logic) in one file
- `.nojekyll` — tells GitHub Pages to serve the files as-is
- `README.md` / `README.en.md` — this document in Korean and English

## Editing note

The Content Security Policy allows only the SHA-256 hashes of the inline script and style (no `unsafe-inline`). If you edit the `<script>` or `<style>` contents of `index.html`, recompute the hashes in the CSP meta tag at the top of the file; with a mismatched hash the browser will refuse to run the script or apply the style.

## Data sources

- The ECO opening list (codes, names, moves) uses the Lichess [chess-openings](https://github.com/lichess-org/chess-openings) dataset (CC0).
- Person photos are freely licensed Wikimedia Commons images (CC0, CC BY, CC BY-SA, public domain), credited under each photo with author, license, and source link.
- Korean opening names use only forms actually used in Korean Wikipedia chess articles and Korean chess communities; proper names without an established Korean form keep the original.
- Rule explanations follow the [FIDE Laws of Chess](https://handbook.fide.com/chapter/E012023).
- Board pieces are Colin M. L. Burnett's cburnett SVG set (the Lichess/Wikipedia default set, multi-licensed GPLv2+ / BSD / GFDL), inlined in the file.
