# ALBUMS / TOP 100

## Files
- `index.html`: album-cover grid (mobile 3 columns, desktop 5 columns).
- `albums.json`: 100 ranked albums derived from the uploaded iTunes library.

## Aggregation rules
- Album titles are normalized to remove disc labels such as `Disc 1`, `Disc 2`, `CD1`, and `CD2`.
- Edition annotations such as `Remastered`, `Deluxe Edition`, `Expanded Edition`, and `Anniversary Edition` are removed where they appear as trailing edition labels.
- Matching normalized editions are combined. For example, Oasis's `(What's the Story) Morning Glory?` standard and TREON Deluxe Edition entries are combined.
- Multi-artist soundtracks / compilations are labeled `コンピレーション`.
- Ranking is based on the maximum Play Count among the tracks belonging to each combined album. Play counts are not included in the public page data and are not displayed.
- The list contains the first 100 albums after sorting; tied albums share the same rank number.

## Publish with GitHub Pages
1. Create a GitHub repository (for example `album-top100`).
2. Upload `index.html` and `albums.json` to the repository root.
3. In repository Settings → Pages, choose deployment from the `main` branch and `/ (root)`.
4. Open the published Pages URL. Press “MusicBrainzでアートワークを検索”.

## Artwork lookup
The page searches the MusicBrainz Release Group API sequentially (about one request per 1.1 seconds), then uses the Cover Art Archive release-group front-cover endpoint. Compilation entries are searched by title without an artist filter. Candidate results are selectable when multiple matches are returned. Search results are cached in the browser's localStorage. A different visitor/browser will perform its own lookup.

Automatic matching is not guaranteed, especially for Japanese releases, soundtracks, and albums with common titles. Check each candidate before treating the displayed artwork as final. The browser's ability to call the MusicBrainz API cross-origin and actual match quality should be tested after publishing. Missing cover art is shown as a placeholder.

## Sources
- MusicBrainz API: https://musicbrainz.org/doc/MusicBrainz_API
- Release Group Search: https://musicbrainz.org/doc/MusicBrainz_API/Search/ReleaseGroupSearch
- Cover Art Archive API: https://musicbrainz.org/doc/Cover_Art_Archive/API
