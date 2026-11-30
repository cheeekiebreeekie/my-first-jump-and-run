# Changelog
## [v1.0.0] - 30.11.2026

### Added
* Save and load from the pause menu, storing the level, position, velocity, material, and ability state in `save/save1.json`
* Controls menu in the pause menu for rebinding keys and mouse buttons, with an animated transition from the pause menu
* Developer documentation in `DOCUMENTATION/`

### Changed
* Pause menu moved from the player's camera into the main scene
* "Settings" button replaced by "Controls"
* Load transitions use a shorter fade (0.1 s), normal transitions keep 2.4 s
* Double jump and stomp recharge on a 0.1 s floor check
* Save folder ignored by git
* README updated

### Fixed
* Abilities restore correctly after load
* Ability labels return to full opacity when available
* Saves and loads work in exported builds
* Save directory created before writing
* Null pointer when no fluid area is found