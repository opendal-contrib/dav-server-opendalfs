# dav-server-opendalfs

[![CI](https://github.com/opendal-contrib/dav-server-opendalfs/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/dav-server-opendalfs/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/dav-server-opendalfs.svg)](https://crates.io/crates/dav-server-opendalfs)
[![Downloads](https://img.shields.io/crates/d/dav-server-opendalfs.svg)](https://crates.io/crates/dav-server-opendalfs)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

`dav-server-opendalfs` is a [`dav-server`](https://github.com/messense/dav-server-rs) implementation using [Apache OpenDAL™](https://opendal.apache.org/) (community-supported).

> **Note:** This project is maintained by members of the Apache OpenDAL™ community as a community-supported integration under `opendal-contrib`. It is developed and released independently outside the Apache Software Foundation (ASF) release process. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

This crate can help you to access ANY storage services with the same WebDAV API.

This crate re-exports `dav_server` so downstream code can use the same version as the integration.

## Installation

Add this crate and an OpenDAL 0.60 backend dependency to your project:

```toml
[dependencies]
dav-server-opendalfs = "0.8"
opendal = "0.60"
```

`dav-server-opendalfs` depends on the released `opendal-core` 0.60 crate. Keep your
direct `opendal` or `opendal-core` dependency on 0.60 so `OpendalFs::new` receives
the matching `Operator` type.

## Useful Links

- Documentation: [docs.rs](https://docs.rs/dav-server-opendalfs/)
- Repository: [GitHub](https://github.com/opendal-contrib/dav-server-opendalfs)
- Apache OpenDAL: [opendal.apache.org](https://opendal.apache.org/)

## Examples

```rust
use anyhow::Result;
use dav_server_opendalfs::dav_server::davpath::DavPath;
use dav_server_opendalfs::dav_server::fs::DavFileSystem;
use dav_server_opendalfs::OpendalFs;
use opendal::services::Memory;
use opendal::Operator;

#[tokio::test]
async fn test() -> Result<()> {
 let op = Operator::new(Memory::default())?;

 let webdavfs = OpendalFs::new(op);

 let metadata = webdavfs
     .metadata(&DavPath::new("/").unwrap())
     .await
     .unwrap();
 println!("{}", metadata.is_dir());

 Ok(())
}
```

By default, `PROPFIND` and directory indexes use the file length, modification
time and strong ETag from the listing when it provides all three. Callers can
see list-time values even if a file later changes or disappears. Directories,
incomplete entries and direct lookups still use `stat`.

Enforce access control on the listing itself. Relying on a failed per-file
`stat` to hide entries is unsupported.

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
