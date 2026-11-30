[Main Page](My_First_Jump_And_Run.md)

# Changelogs

This page describes where the project's changelogs live and how to write a new entry.

## Files

| File | Purpose |
| :--- | :--- |
| `CHANGELOG.md` | The current version |
| `changelogs/CHANGELOG_TEMPLATE.md` | Template for a new version |
| `changelogs/CHANGELOGvX.Y.Z.md` | Archived entries for earlier versions |

## Version numbers

Versions use three parts, `vMAJOR.MINOR.PATCH`, for example `v0.2.3`.

## Entry format

Each version starts with a heading in this form, with the date as `DD.MM.YYYY`:

```markdown
## [v0.2.3] - 01.10.2026
```

Under the heading, use three sections in this order: `### Added`, `### Changed`, and `### Fixed`. Keep the sections even when they are empty, as the template does.

Write each entry as a bullet with `*`, starting with the change itself. Name the file or function when a developer would need it, as in the `v0.0.4` entry for the drag equation.

## Creating a new version

1. Copy `CHANGELOG.md` to `changelogs/CHANGELOGvX.Y.Z.md`, using the version it currently describes.
2. Replace the contents of `CHANGELOG.md` with the template and set the new version and date.
3. Fill in `Added`, `Changed`, and `Fixed`.