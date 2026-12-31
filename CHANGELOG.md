# Changelog

## Unreleased

### Changed

- `PROPFIND` and directory indexes reuse file length, modification time, and
  strong ETag from directory listings when all three are available, while
  directories, incomplete entries, and direct lookups still use `stat`.

### Fixed

- Creating a nested resource with `PUT` when its parent collection is missing
  is now rejected instead of creating the resource; ordinary creates return
  `409 Conflict`, while `If-None-Match: *` can return `412 Precondition Failed`.
  Overwriting an existing nested resource continues to work.
- Overwriting `MOVE` now rejects moves where either path contains the other,
  unsupported file renames, and non-empty collection moves on backends without
  native rename, leaving both paths intact.
- Unfinished writes attempt a best-effort abort when a request is interrupted
  or its body ends with an error.
- Paths below a regular file now return `404 Not Found` for `GET`, `HEAD`,
  `PROPFIND`, `DELETE`, `COPY`, and `MOVE`.

### Documentation

- Documented compatibility with OpenDAL 0.60 and `dav-server` 0.12, the
  built-in `memory` URI scheme, and operator construction through OpenDAL's
  registry.
