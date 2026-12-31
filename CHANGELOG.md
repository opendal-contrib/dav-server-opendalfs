# Changelog

## Unreleased

### Changed

- `PROPFIND` and directory indexes reuse file length, modification time, and
  strong ETag from directory listings when all three are available, while
  directories, incomplete entries, and direct lookups still use `stat`.

### Fixed

- Creating a nested resource with `PUT` when its parent collection is missing
  now returns `409 Conflict` per RFC 4918 §9.7.1 on all backends. Overwriting
  an existing nested resource continues to work.
- Overwriting `MOVE` now verifies that the operation can complete before the
  destination is removed: unsupported file renames and moves where either path
  contains the other fail with `403 Forbidden` and leave both paths intact.
- Unfinished writes are aborted when a request is interrupted or its body ends
  with an error.
- Paths below a regular file now return `404 Not Found` for WebDAV operations.

### Documentation

- Documented compatibility with OpenDAL 0.60 and `dav-server` 0.12, the
  built-in `memory` URI scheme, and operator construction through OpenDAL's
  registry.
