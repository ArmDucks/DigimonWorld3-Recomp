# Changelog

## v0.0.3

### Added
- Fast-forward music: `system.fast_forward_music` (`muted` or `normal`) keeps the sequenced background music at its
  original tempo and pitch during 2x and 4x fast-forward. Muted stays the default. Effects and movie audio stay muted,
  and unlimited fast-forward and unverified disc versions fall back to muted. USA release only. Also available as
  `--fast-forward-music` and in the in-game settings as "FF Music". Contributed by André Luis.

### Fixed
- Windows CI and release builds failed after the runner image moved to a newer Visual Studio STL. They now install
  Clang 22.1.8.

### Known issues
- Some players report an endless loading screen leaving Jungle Shrine for the Catacombs (#5). Still being investigated.

## v0.0.2

### Added
- European (PAL) release support.
- Field map load detection from CD sector reads.

### Changed
- Hook addresses are selected from the boot file of the disc.
- macOS builds use the macos-15 runner.

## v0.0.1

First public build.
