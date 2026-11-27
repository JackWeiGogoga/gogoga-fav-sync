# Changelog

All notable changes to gogoga Fav Sync are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/). 中文版见 [CHANGELOG.zh-CN.md](CHANGELOG.zh-CN.md).

## [Unreleased]

### Fixed
- With several unavailable Bilibili videos (all titled "已失效视频"), sync failed with "Destination file already exists" and could overwrite one video's note with another's. Before taking a file name, sync now checks the `id` of any note already there and adds a suffix if it belongs to another item.

### Changed
- Unavailable items (deleted, made private or taken down — Bilibili shows "已失效视频") no longer go into the vault: sync doesn't create notes for them and moves existing ones to the trash. Notes you've written in under "我的笔记" are kept.
- Unfavorited items are removed too: for each changed Bilibili folder sync makes one extra request for its full id list, and X bookmarks are paged to the end every time (one or two requests for a few dozen). Notes no longer in your favorites go to the trash (ones you've written in are kept). Nothing is removed when the list is incomplete or a folder allow/block list is set; if a sync would remove more than 30% at once it removes nothing and says so — run "Full sync" from the command palette once you've checked.

### Fixed (cont.)
- Incremental sync progress was lost when Obsidian restarted, so the next sync rescanned everything. It is now kept.

## [0.2.0] - 2026-10-15

### Added
- English and Simplified Chinese interface, following Obsidian's language.
- English README with a Simplified Chinese translation.

## [0.1.1] - 2026-10-14

### Changed
- Reworded the plugin description.

## [0.1.0] - 2026-10-14

First public release.

### Added
- Syncs Bilibili favorites and X (Twitter) bookmarks into notes, on desktop and mobile.
- Bilibili QR code login, no manual cookie export.
- An item in several folders becomes one note that lists all of them; moving it to another folder moves the note instead of duplicating it.
- Folders, file names and tags come from templates you can change in settings.
- Each sync rewrites only the plugin's own section; your text and frontmatter fields are never overwritten.
- Incremental sync with an adjustable request interval; it stops at once when Bilibili rate-limits.

[0.2.0]: https://github.com/JackWeiGogoga/gogoga-fav-sync/compare/0.1.1...0.2.0
[0.1.1]: https://github.com/JackWeiGogoga/gogoga-fav-sync/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/JackWeiGogoga/gogoga-fav-sync/releases/tag/0.1.0
