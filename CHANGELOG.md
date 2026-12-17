## [1.0.1](https://github.com/Diaszano/NerdFonts/compare/v1.0.0...v1.0.1) (2026-12-17)

### Bug Fixes

* improve Nerd Fonts installation on Linux and macOS ([#14](https://github.com/Diaszano/NerdFonts/issues/14)) ([f97f281](https://github.com/Diaszano/NerdFonts/commit/f97f281877395b71cd929402829e7603c1a3967d))

### Performance Improvements

* implementar downloads e instalações paralelas no backend direct ([bdeeae2](https://github.com/Diaszano/NerdFonts/commit/bdeeae22de2ff484051c05e3fb1429941f155455))

# 1.0.0 (2025-12-14)


### Features

* add an interactive installation script for Nerd Fonts using Homebrew and fzf ([48da246](https://github.com/Diaszano/NerdFonts/commit/48da246fec3270606515271b7ffc184064c1a464))

## Unreleased

- Prefer direct user installation on Linux and Homebrew with direct fallback on macOS.
- Preserve exact Homebrew/Pacman package names; cache catalogs and resolve known aliases.
- Install direct font families in isolated folders with validated ownership manifests.
- Remove only tracked font files; preserve unmanaged and legacy installations.
- Validate CLI/backend/jobs, retry transient downloads and clean up interrupted jobs.
- Propagate development bootstrap errors and add offline tests, lint and Linux/macOS CI.
