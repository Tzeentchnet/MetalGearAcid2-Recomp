# Changelog

All notable user-visible changes are documented here.

## [0.1.3] - 2026-12-28

### Changed

- `recomplauncher.json` tells RecompLauncher that Play opens the game itself, not
  a launcher window.

## [0.1.2] - 2026-12-28

### Changed

- Updated the `psp-recomp` runtime to `28e7c5a`. Regenerate the game code and
  rebuild with `install.bat`, or press **Set Up Again** in RecompLauncher.
- Vulkan prepares textures, including replacement card art, on a background
  thread and keeps its compiled pipelines between runs.
- Files the game writes outside its save folder go to
  `%LOCALAPPDATA%\Metal Gear Acid 2 Recomp` instead of `%LOCALAPPDATA%\KZLRecomp`.

### Fixed

- The game no longer closes with `interpreter stopped at 0x089c0284 ...
  unimplemented instruction`, reported when loading Mission 2.
- Skipping a movie no longer closes the game or leaves it hanging.
- With D3D12, the game no longer freezes for several seconds, with green
  figures on screen, when the opening credits movie starts.
- The Konami and Kojima Productions logos no longer show white specks along
  their bottom and right edges.
- When the game stops on an error, the log keeps the final message.
- An invalid `graphics.ini` or `input.ini` no longer stops the game from
  starting; it uses the default settings and leaves the file unchanged.
- The benchmark tools read the graphics settings from the game's log again.

## [0.1.1] - 2026-11-27

### Changed

- Startup remembers a verified ISO, so later starts no longer read the whole
  disc image; replacing or modifying it, or `SR_ISO_VERIFY=full`, checks it
  again.

## [0.1.0] - 2026-11-27

### Added

- Source-only build and installation flow for the verified USA v1.00 disc.
- D3D12, Vulkan, and software rendering in one launcher-driven executable.
- 1x-8x internal rendering and optional xBRZ texture scaling.
- Optional D3D12 SMAA 1x High post-process anti-aliasing.
- Optional startup shortcut that completes memory-stick/title initialization
  and transitions directly to the main menu.
- Drag-and-drop installer input for supported ISO files and single-ISO ZIP
  archives.
- Controller configuration, secure savedata loading/import, audio, media HLE,
  fullscreen presentation, and deterministic benchmark tooling.
- Public source checks that require no copyrighted game data.
- RecompLauncher support: `recomplauncher.json`, windowless `play.bat
  --prepare` and `--play` modes, `mga2.exe --play` to start without the setup
  windows, and a tag-triggered workflow that drafts the source release zip.
- CSO and CHD disc images, converted once to an ISO during installation.
- Full screen at startup in RecompLauncher's Big Picture mode, with a Window
  setting to choose, and controller-window button names for Xbox or
  PlayStation controllers; either spelling is accepted.

### Changed

- Installation now runs a consolidated prerequisite preflight and reports all
  detected blockers before ISO extraction or build work begins.
- Benchmark cases isolate memory sticks, record effective settings and input
  identities, and distinguish diagnostic runs from fixed-profile results.
- Visual comparisons require a locally attested reference for scene-validation
  claims and surface Vulkan validation-layer errors.
- Generation verifies input hashes and toolkit identity, stages split sources,
  and publishes an explicit source manifest. Unsupported toolkits require a
  development override; the unsupported single-file mode was removed.
- Source checks run on Windows and Linux and inspect reachable Git history for
  common protected or generated files.

### Known limitations

- This is not a full-game compatibility release.
- Secure save creation/reload, complete media coverage, full playthroughs, and
  long soak runs remain unvalidated.
- Some later scenes remain below the fixed-quality 60 FPS performance target.
- Builds require a user-supplied, SHA-1-verified ULUS-10077 v1.00 ISO and the
  clean `psp-recomp` revision pinned in `config/mga2.toml`.
- The installer requires an ASCII-only absolute ISO or ZIP source path; Unicode
  path support is not yet validated end-to-end.
- Historical gameplay, benchmark, and visual results have not been rerun with
  the stricter release-preparation checks.

[0.1.3]: https://github.com/Tzeentchnet/MetalGearAcid2-Recomp/releases/tag/v0.1.3
[0.1.2]: https://github.com/Tzeentchnet/MetalGearAcid2-Recomp/releases/tag/v0.1.2
[0.1.1]: https://github.com/Tzeentchnet/MetalGearAcid2-Recomp/releases/tag/v0.1.1
[0.1.0]: https://github.com/Tzeentchnet/MetalGearAcid2-Recomp/releases/tag/v0.1.0
