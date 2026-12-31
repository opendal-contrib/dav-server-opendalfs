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
- Overwriting `MOVE` now rejects moves where either path contains the other,
  unsupported file renames, and non-empty collections on backends without
  native rename with `403 Forbidden`, leaving the source and destination
  intact. Other moves still rely on backend rename support and can fail after
  the destination has been removed.
- Unfinished writes attempt a best-effort abort when a request is interrupted
  or its body ends with an error. Cleanup depends on a running executor and on
  the abort succeeding.
- Paths below a regular file now return `404 Not Found` for `GET`, `HEAD`,
  `PROPFIND`, `DELETE`, `COPY`, and `MOVE`. Other methods keep dav-server status
  mapping; for example, `MKCOL` can return `409 Conflict`.

### Documentation

- Documented compatibility with OpenDAL 0.60 and `dav-server` 0.12, the
  built-in `memory` URI scheme, and operator construction through OpenDAL's
  registry.
