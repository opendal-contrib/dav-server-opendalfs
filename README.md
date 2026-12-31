# dav-server-opendalfs

[![CI](https://github.com/opendal-contrib/dav-server-opendalfs/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/dav-server-opendalfs/actions/workflows/ci.yml)
[![Crates.io](https://img.shields.io/crates/v/dav-server-opendalfs.svg)](https://crates.io/crates/dav-server-opendalfs)
[![Downloads](https://img.shields.io/crates/d/dav-server-opendalfs.svg)](https://crates.io/crates/dav-server-opendalfs)
[![docs.rs](https://docs.rs/dav-server-opendalfs/badge.svg)](https://docs.rs/dav-server-opendalfs)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

`dav-server-opendalfs` is a [`dav-server`](https://github.com/messense/dav-server-rs) implementation using [Apache OpenDAL™](https://opendal.apache.org/).

> **Note:** This project is community-maintained by the `opendal-contrib` community and is independently developed and released outside the Apache Software Foundation (ASF). It was derived from the `dav-server` integration originally developed in the Apache OpenDAL project. The Apache OpenDAL PMC does not maintain, audit, endorse, provide user support, or handle security/CVE reports for this project. Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

This crate can help you to access ANY storage services with the same WebDAV API.

This crate re-exports `dav_server` so downstream code can use the same version as the integration.

## Compatibility

`dav-server-opendalfs` 0.8.0 is built against released OpenDAL 0.60 and `dav-server` 0.12:

| `dav-server-opendalfs` | `opendal` / `opendal-core` | `dav-server` | MSRV |
| --- | --- | --- | --- |
| `0.8.0` | `0.60` | `0.12` | `1.95` |
| `0.7.11` | `0.59` | `0.11` | `1.91` |

Older releases require the OpenDAL and `dav-server` versions listed in their published `Cargo.toml`.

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
- Crates.io: [dav-server-opendalfs](https://crates.io/crates/dav-server-opendalfs)
- Apache OpenDAL: [opendal.apache.org](https://opendal.apache.org/)

## Operator construction

`dav-server-opendalfs` is a WebDAV adapter, not an OpenDAL storage service. It does not
register a URI scheme in `OperatorRegistry`; pass an `Operator` created with a builder
or through the registry to `OpendalFs::new`.

`opendal-core` 0.60 always registers the `memory` scheme:

```rust
use dav_server_opendalfs::OpendalFs;
use opendal::Operator;
use opendal::Result;

fn main() -> Result<()> {
    let op = Operator::from_uri("memory://")?;
    let _webdavfs = OpendalFs::new(op);
    Ok(())
}
```

Other schemes must be registered before URI construction. The `opendal` facade registers
services enabled through `services-*` features when its default `auto-register-services`
feature is active, or after calling `opendal::init_default_registry()`. Split service
crates provide their own `register_*_service` functions that accept `OperatorRegistry::get()`.

## Examples

The test below uses `anyhow` and `tokio` in addition to the dependencies above.
Add them to your `[dev-dependencies]`:

```toml
[dev-dependencies]
anyhow = "1"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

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

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE) for
attribution, derivation and community-maintenance information.
