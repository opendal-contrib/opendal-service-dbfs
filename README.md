# opendal-service-dbfs

[![CI](https://github.com/opendal-contrib/opendal-service-dbfs/actions/workflows/ci.yml/badge.svg)](https://github.com/opendal-contrib/opendal-service-dbfs/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/opendal-service-dbfs.svg)](https://crates.io/crates/opendal-service-dbfs)
[![docs.rs](https://img.shields.io/docsrs/opendal-service-dbfs)](https://docs.rs/opendal-service-dbfs/0.60.0)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://github.com/opendal-contrib/opendal-service-dbfs/blob/main/LICENSE)

> **Note:** `opendal-service-dbfs` is derived from the Apache OpenDAL DBFS service and is independently developed, released, and community-maintained outside the Apache Software Foundation (ASF) release process. The Apache OpenDAL PMC does not maintain, audit, endorse, provide user support, or handle security/CVE reports for this project.
>
> Apache OpenDAL, OpenDAL, and Apache are trademarks of the Apache Software Foundation.

`opendal-service-dbfs` provides access to the Databricks File System for
applications built with Apache OpenDAL.

## Use with `opendal-core`

Add the split crates directly:

```shell
cargo add opendal-core opendal-service-dbfs
```

Pass a configured service builder to `Operator::new`:

```rust
use opendal_core::{Operator, OperatorRegistry, Result};
use opendal_service_dbfs::{DBFS_SCHEME, Dbfs, register_dbfs_service};

fn build_operator(builder: Dbfs) -> Result<Operator> {
    Operator::new(builder)
}

fn build_from_uri(token: &str) -> Result<Operator> {
    register_dbfs_service(OperatorRegistry::get());
    Operator::from_uri((
        "dbfs://adb-1234567890123456.78.azuredatabricks.net/root",
        [("token", token)],
    ))
}

fn build_from_iter(token: &str) -> Result<Operator> {
    register_dbfs_service(OperatorRegistry::get());
    Operator::via_iter(
        DBFS_SCHEME,
        [
            (
                "endpoint".to_string(),
                "https://adb-1234567890123456.78.azuredatabricks.net".to_string(),
            ),
            ("token".to_string(), token.to_string()),
        ],
    )
}
```

`register_dbfs_service` registers the `dbfs` scheme with `OperatorRegistry`.
Registration is only needed for scheme-driven construction through
`Operator::from_uri` or `Operator::via_iter`; direct construction through
`Operator::new` does not require it. A `dbfs://` URI maps its authority to the
`https://` endpoint and its path to the root; pass `token` as a query
parameter or extra option.

Services that send HTTP requests also require an HTTP transport in
`OperationContext`. See the
[`opendal-core` 0.60 documentation](https://docs.rs/opendal-core/0.60.0/opendal_core/).

## Compatibility

| `opendal-service-dbfs` | `opendal-core` |
| --- | --- |
| 0.60.0 | 0.60.0 |

## Documentation

- [crates.io package](https://crates.io/crates/opendal-service-dbfs)
- [Rust API documentation](https://docs.rs/opendal-service-dbfs/0.60.0)

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/opendal-contrib/opendal-service-dbfs/blob/main/LICENSE) and [NOTICE](https://github.com/opendal-contrib/opendal-service-dbfs/blob/main/NOTICE).
