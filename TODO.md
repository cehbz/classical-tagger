# TODO

## Metadata
- [1 lg, rated 2026-12-23] Extract metadata from sites besides Discogs. In order: Classical Archives, Naxos, ArkivMusic, Presto Classical, Harmonia Mundi.
- [2 med, rated 2026-12-23] Parse artist strings such as "Soloist, Ensemble, Conductor", with several soloists, and detect roles that aren't given.
- [1 sm, rated 2026-12-23] Take the arranger from a track title ("arr. by", "arranged by", "arr.") into the track's artists.

## Validation
- [1 med, rated 2026-12-23] Check that movement numbers (I., II. or 1., 2.) are consistent across a work, as INFO.
- [2 sm, rated 2026-12-23] Compare the disc number in the tag with the one in the directory path (CD1/, CD2/), and check that discs above 1 have their subdirectories, or the reverse.
- [2 sm, rated 2026-12-23] Compare the album title tag with the directory name, which is only a fallback now.
- [1 sm, rated 2026-12-23] Make a small difference between a track's title tag and its filename (typos, abbreviations) a warning, not an error.
- [3 sm, rated 2026-12-25] Rule 2.3.1 (no archive files) never sees an archive in a local directory: `findFLACFiles` (`internal/scraping/local_extractor.go`) lists only `.flac` files.
- [1 sm, rated 2026-12-23] Check that every track's name ends in `.flac`.
- [1 sm, rated 2026-12-23] Say in the track number check that 3 in the tag and 03 in the filename agree.
- [2 med, rated 2026-12-23] Rule 2.3.15: check that a multi-disc album uses one numbering scheme (subdirectories, successive or prefix), and that successive numbers in one directory are successive.
- [2 med, rated 2026-12-23] Make rule file names, comments and `RuleMetadata` match the rules in the Rules and Guides folder that they implement.
- [1 sm, rated 2026-12-23] Split `TagAccuracyVsReference` into album and track rules.

## Tools
- [1 med, rated 2026-12-23] Test fixtures: FLAC files with various tags in `testdata/`, used by the integration tests, with how they were made.
- [1 med, rated 2026-12-23] Configuration of validation levels, custom rules, preferred metadata sources and output format.
- [1 med, rated 2026-12-23] Process several albums in one run, in parallel, with progress and a summary.
- [1 med, rated 2026-12-23] Cover art: download, embed, extract, and check its dimensions.
- [1 lg, rated 2026-12-23] Formats besides FLAC: MP3, M4A, DSD/DSF.
- [1 med, rated 2026-12-23] Undo: record changes and roll them back, all or some.
- [1 lg, rated 2026-12-23] Web interface: validate dropped album folders, show a diff of changes, batch operations.

## Documentation
- [1 sm, rated 2026-12-23] User guide: a FAQ, complete workflow examples, perhaps videos.
- [1 med, rated 2026-12-23] GoDoc for the public API, architecture diagrams, integration examples and a contributing guide.
