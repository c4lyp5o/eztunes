# Changelog

All notable changes to eztunes are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org).

## [Unreleased]

## [1.0.4] - 2027-01-01

### Changed
- Dependencies updated.

## [1.0.3] - 2026-12-08

### Changed
- `compose.example.yml` is proxy-neutral: the published `:latest` image on a published port, data in `./<app>-data`, no proxy labels. The README's **Run behind a reverse proxy** section covers the rest.

## [1.0.2] - 2026-12-06

### Changed
- Dependencies updated to their latest releases, with Biome 2.6.10 as the linter.

## [1.0.1] - 2026-11-22

### Changed
- Logs go to the console (`docker logs`) and to rotating files in `$DATA_DIR/logs` (`eztunes.log`, `eztunes-worker.log`): 5 MB per file, 3 files kept. Each process writes its own file.
- The Docker image follows the ez standard: Alpine, runs as the unprivileged `bun` user (uid 1000), and a `HEALTHCHECK` that reports healthy within seconds of start.
- CI is two workflows, `test.yml` and `publish.yml`. Merging to `master` publishes `:<version>`, `:latest` and `:sha-<commit>` after the tests (and an image boot check) pass; a `vX.Y.Z` tag is optional and adds a GitHub Release.
- Every push to `development` publishes `:development` and `:sha-<commit>` after the tests, so unreleased changes can be tried without touching `master`.
- The image no longer starts as root to fix volume ownership. A bind-mounted data folder must be owned by uid 1000.
- Header, sidebar and sign-in use the shared ez `Brand`: the ez icon and the lowercase name.
- Dependencies updated (majors kept only where the tests passed), Docker image on oven/bun 1.4.5, Biome as the linter, and the shared ez favicon.

## [1.0.0]

Baseline for this changelog. See the git history for earlier changes.
