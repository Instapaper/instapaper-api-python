# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-12-07

### Added

- `bookmarks.upload()` saves a plain text or Markdown file as a bookmark from a path, a binary file object, or bytes. Requires a Premium account.
- `BookmarkCategory.TEXT` (5) and `BookmarkCategory.MARKDOWN` (6). These bookmarks were previously reported as `ARTICLE`.

## [1.0.0] - 2026-09-29

### Added

- Client for the Instapaper API v2: bookmarks, folders, tags, highlights, and the current user.
- Pagination with `bookmarks.iterate()` and change syncing with `bookmarks.changes()` and `bookmarks.sync()`.
- `bookmarks.list()` returns a page you can loop over, index, and take the `len` of directly.
- Parsed article text with `bookmarks.parse()`, including Instaparser keys for non-personal use.
- OAuth 2 helpers for building the authorization URL and exchanging a code for an access token.
- Typed models and an exception hierarchy keyed on HTTP status.
