# Changelog

What changed in each version of Obsidotion, newest first. Every version here is a GitHub release. The "v2" release, published two minutes before 1.0.4 while automatic releases were being set up, holds the same 1.0.4 plugin and is not a separate version.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Docs: README rewritten in plain English, with a new share and support footer, a "You might also like" row of other apps and the new OpenStore address. The hire and sponsor text was removed.

## [1.1.0] - 2026-11-16

### Added

- Pull also adds notes for new pages made in Notion.
- Notion rate limits (429) are retried, and Notion's own error messages are shown.
- Tests for syncing, run on every change.
- Docs: a Sponsor button and a paid support section in the README.

### Changed

- Pull asks for confirmation once, and only when something will change.
- Frontmatter is read and written with a proper YAML parser, so lists like tags, quotes and comments are kept.
- A simpler README.

### Fixed

- Upload no longer archives Notion pages it did not make (pages made in Notion or by another vault), and archives nothing after a note fails to read.
- Pull no longer overwrites notes right after an upload: it compares with what Notion looked like at the last sync.
- Notes longer than 100 blocks can be uploaded.
- Pull keeps nested lists and tables, keeps paragraphs apart and numbers lists correctly.
- The logger no longer breaks the plugin on Obsidian mobile.
- The release build installs again.
- Docs: a contact email that pointed nowhere.

### Removed

- Old unused parts: the separate upload, download and sync manager services and the sync status window.

## [1.0.4] - 2025-06-20

### Added

- Each release now has a ready-to-install `obsidotion-plugin.zip`, built automatically.
- Docs: install steps for the zip from releases and for building it yourself.

### Changed

- The plugin code was rewritten, with upload to Notion and pull from Notion buttons and new icons.
- The build works without a `.env` file; the file is only needed to copy the build into a vault automatically.

## [1.0.3] - 2024-06-05

### Changed

- Updated files to follow the Obsidian plugin rules.

## [1.0.2] - 2024-05-27

### Fixed

- Bullet points from Notion blocks.

## [1.0.1] - 2024-05-26

### Changed

- Renamed some classes so the plugin can be published to the Obsidian plugin store.

## [1.0.0] - 2024-05-25

### Added

- First release: an Obsidian plugin that uploads your whole vault to a Notion database and downloads the database back into Obsidian. Works on Windows, Android and the other platforms Obsidian runs on.
- Docs: screenshots and how-to steps in the README.
