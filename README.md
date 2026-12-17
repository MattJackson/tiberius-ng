<p align="center">
  <a href="https://github.com/sponsors/MattJackson"><img src="https://img.shields.io/badge/Sponsor-%E2%9D%A4-ea4aaa?logo=github-sponsors" alt="Sponsor"></a>
</p>

<h1 align="center">tiberius-ng</h1>

<p align="center">
  <b>An actively maintained, async, pure-Rust Microsoft SQL Server (TDS 7.2–8.0) driver.</b><br>
  Runtime-agnostic · TLS-first (incl. TDS 8.0 strict &amp; FIPS/custom rustls providers) · Hardened &amp; audited.
</p>

<p align="center">
  <a href="https://crates.io/crates/tiberius-ng"><img src="https://img.shields.io/crates/v/tiberius-ng.svg" alt="crates.io"></a>
  <a href="https://docs.rs/tiberius-ng"><img src="https://docs.rs/tiberius-ng/badge.svg" alt="docs.rs"></a>
  <a href="https://crates.io/crates/tiberius-ng"><img src="https://img.shields.io/crates/d/tiberius-ng.svg" alt="downloads"></a>
  <img src="https://img.shields.io/badge/MSRV-1.88-blue.svg" alt="MSRV 1.88">
  <a href="#license"><img src="https://img.shields.io/crates/l/tiberius-ng.svg" alt="license"></a>
  <br>
  <a href="https://github.com/MattJackson/tiberius-ng/actions/workflows/test.yml"><img src="https://github.com/MattJackson/tiberius-ng/actions/workflows/test.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/MattJackson/tiberius-ng/actions/workflows/security.yml"><img src="https://github.com/MattJackson/tiberius-ng/actions/workflows/security.yml/badge.svg?branch=main" alt="security audit"></a>
  <a href="https://codecov.io/gh/MattJackson/tiberius-ng"><img src="https://codecov.io/gh/MattJackson/tiberius-ng/branch/main/graph/badge.svg" alt="coverage"></a>
  <a href="CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg" alt="PRs welcome"></a>
</p>

---

**`tiberius-ng`** speaks the Microsoft Tabular Data Stream (TDS) protocol directly in pure Rust—talking to **Microsoft SQL Server** and **Azure SQL** on Linux, macOS, and Windows with no ODBC, no FreeTDS, and no C database client. It is runtime-agnostic: pass any `AsyncRead + AsyncWrite` stream (Tokio, smol, or custom transports) and the driver handles framing, TLS, authentication, queries, stored procedures, transactions, and bulk loads.

> ### About this project
>
> `tiberius-ng` is the actively maintained continuation of [`tiberius`](https://github.com/tiberius-rs/tiberius), carrying every upstream fix together with TDS 8.0 strict encryption, pluggable per-connection `rustls` crypto providers (`rustls-no-provider`), `secrecy`-backed credential handling, bounded timeouts, and hardened wire decoders.
>
> The published crates.io package is **`tiberius-ng`** (with derive macro crate **`tiberius-ng-macros`**), while the Rust library target stays **`tiberius`**—so downstream code keeps `use tiberius::...` unchanged.

## Highlights

- **Runtime-agnostic async I/O** — works with Tokio, smol, or any `AsyncRead + AsyncWrite + Unpin + Send` stream.
- **Modern TLS & TDS 8.0 "strict"** — `native-tls`, `rustls` (rustls 0.23 / `tokio-rustls` 0.26), `rustls-no-provider` (bring your own `CryptoProvider`, e.g. FIPS or `ring`, per connection via `Config::tls_crypto_provider`), or `vendored-openssl`; ALPN `tds/8.0`, `hostname_in_certificate`, mutual-TLS client certificates, additive multi-cert `trust_cert_ca`, in-memory `trust_cert_ca_bundle`, and optional `rustls-webpki-roots`.
- **Complete authentication** — SQL logins, Windows SSPI on Windows, pure-Rust NTLM on Linux/macOS (`sspi-rs`, no Kerberos needed), Kerberos/GSSAPI on Unix (`integrated-auth-gssapi`), and Microsoft Entra ID / Azure AD tokens (`AuthMethod::aad_token`). Credentials are stored in `secrecy::SecretString` (zeroized on drop, redacted in `Debug`).
- **Full SQL Server workloads** — parameterized queries, `IN (…)` helpers (incl. >2,100 params), stored procedures via `Command` with named/OUT params and table-valued parameters (`#[derive(TableValueRow)]` supporting `Copy`, owned, and borrowed fields), real TDS Transaction Manager requests, bulk insert with `SqlBulkCopyOption` flags, `ORDER` hints, and automatic `INSERT BULK` column collations, `MultiSubnetFailover`, and Attention-based query cancellation.
- **Resilient & hardened** — bounded default handshake (15s) and command (30s) timeouts, an in-house ADO.NET-superset connection-string parser (handles `=` in passwords), legacy CP437/CP850 code pages, opt-in lossy UTF-16/code-page decoding, `Row::builder()` for unit tests, `cargo-deny` supply-chain auditing, and ~95% CI line coverage against live SQL Server.

## Installation

Add `tiberius-ng` to `Cargo.toml` (MSRV: **Rust 1.88**):

```toml
[dependencies]
tiberius = { package = "tiberius-ng", version = "0.14" }
```

Your code imports the crate as `tiberius`:

```rust
use tiberius::{AuthMethod, Client, Config};
```

For pure-Rust TLS without native OpenSSL/Schannel/Secure Transport:

```toml
[dependencies]
tiberius = { package = "tiberius-ng", version = "0.14", default-features = false, features = ["tds80", "rustls"] }
```

<details>
<summary>Migrating from <code>tiberius</code> 0.12 or <code>tiberius-ng</code> 0.13?</summary>

- **From `tiberius` 0.12:** replace `tiberius = "0.12"` with `tiberius = { package = "tiberius-ng", version = "0.14" }`. Import paths (`use tiberius::...`) are unchanged. Note the safer 0.14 defaults below.
- **Key breaking changes in `0.14`:**
  - `AuthMethod::AADToken` now wraps `secrecy::SecretString` instead of `String` (constructing via `AuthMethod::aad_token(...)` is unchanged).
  - `Config::handshake_timeout` defaults to **15s** and `Config::command_timeout` defaults to **30s** (pass `None` to wait indefinitely).
  - `Config::from_ado_string` / `from_jdbc_string` default omitted `Encrypt` to `EncryptionLevel::Required` (opt out explicitly with `Encrypt=false` or `Encrypt=DANGER_PLAINTEXT`).
  - Repeated `Config::trust_cert_ca(...)` calls now accumulate instead of replacing, and empty CA files/bundles return an error.
  - `BaseMetaDataColumn` adds `pub table_name: Option<String>` and `ColumnFlag` mid-bit positions now match MS-TDS §2.2.7.4.
  - `sql-browser-async-std` is removed; use `sql-browser-tokio` or `sql-browser-smol`.

See [CHANGELOG.md](CHANGELOG.md) for the full release notes.
</details>

## Quick Start (Tokio)

```rust,no_run
use tiberius::{AuthMethod, Client, Config};
use tokio::net::TcpStream;
use tokio_util::compat::TokioAsyncWriteCompatExt;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let mut config = Config::new();
    config.host("localhost");
    config.port(1433);
    config.authentication(AuthMethod::sql_server("SA", "<YourStrong@Passw0rd>"));
    config.trust_cert(); // Development only — use system roots or trust_cert_ca in production

    let tcp = TcpStream::connect(config.get_addr()).await?;
    tcp.set_nodelay(true)?;

    let mut client = Client::connect(config, tcp.compat_write()).await?;

    let row = client
        .query("SELECT @P1 AS greeting", &[&"hello world"])
        .await?
        .into_row()
        .await?
        .unwrap();

    assert_eq!(Some("hello world"), row.get("greeting"));
    Ok(())
}
```

Prefer connection strings or a fluent builder? Both `Config::from_ado_string("Server=tcp:localhost,1433;User Id=SA;Password=…;Encrypt=strict;")`, `Config::from_jdbc_string(…)`, and [`ConfigBuilder`](https://docs.rs/tiberius-ng/latest/tiberius/struct.ConfigBuilder.html) (`Config::builder()`) are supported.

## TDS 8.0 Strict & Custom / FIPS `rustls` Providers

Use `rustls-no-provider` when your application supplies its own `rustls::crypto::CryptoProvider` (for example, a FIPS-validated provider or `ring`) without pulling `aws-lc-rs` from `tokio-rustls`:

```toml
[dependencies]
tiberius = { package = "tiberius-ng", version = "0.14", default-features = false, features = ["tds80", "rustls-no-provider"] }
```

```rust,no_run
use std::sync::Arc;
use tiberius::{Config, EncryptionLevel};
use tokio_rustls::rustls::{crypto::CryptoProvider, version};

fn build_strict_tls13_config(provider: Arc<CryptoProvider>) -> tiberius::Result<Config> {
    let mut config = Config::new();
    config.host("sql.example.com");
    config.port(1433);
    config.encryption(EncryptionLevel::Strict); // TDS 8.0: TLS before pre-login, ALPN tds/8.0
    config.tls_crypto_provider(provider, &[&version::TLS13])?;
    Ok(config)
}
```

`Config::tls_crypto_provider` preserves full certificate/hostname validation, client-certificate loading, and ALPN, rejects `trust_cert()` or encryption levels other than `Required`/`Strict` (rechecked before any wire I/O), and asserts that a FIPS provider yields a FIPS `ClientConfig`.

## Feature Flags

The three TLS backends (`native-tls`, `rustls` / `rustls-no-provider`, and `vendored-openssl`) are mutually exclusive.

| Feature | Purpose | Default |
|---|---|:---:|
| `tds73` | TDS 7.3 date/time types (`date`, `time`, `datetime2`, `datetimeoffset`) | ✅ |
| `tds80` | TDS 8.0 support incl. `EncryptionLevel::Strict` (implies `tds73`; requires a TLS backend) | ✅ |
| `winauth` | Windows SSPI integrated authentication (Windows targets) | ✅ |
| `native-tls` | TLS via the OS stack (Schannel / Secure Transport / OpenSSL) | ✅ |
| `rustls` | Pure-Rust TLS via `rustls` 0.23 with `aws-lc-rs` (honors a process-installed `CryptoProvider`) | |
| `rustls-no-provider` | `rustls` 0.23 backend without `aws-lc-rs`; supply a provider via `Config::tls_crypto_provider` or `CryptoProvider::install_default` | |
| `rustls-webpki-roots` | Compiled-in Mozilla root CA store for `Config::trust_webpki_roots()` (implies `rustls`) | |
| `vendored-openssl` | Statically linked OpenSSL via `opentls` | |
| `time` | Date/time column conversions via the `time` crate (recommended) | |
| `chrono` | Date/time column conversions via `chrono` (legacy; prefer `time`) | |
| `rust_decimal` | `numeric` / `decimal` conversions via `rust_decimal::Decimal` | |
| `bigdecimal` | `numeric` / `decimal` conversions via `bigdecimal::BigDecimal` | |
| `serde` | `Serialize` / `Deserialize` for `Row`, `Column`, `ColumnData`, `Numeric`, and time/XML types | |
| `sql-browser-tokio` | Resolve SQL Server named instances via SQL Browser on Tokio | |
| `sql-browser-smol` | Resolve SQL Server named instances via SQL Browser on smol | |
| `integrated-auth-gssapi` | Kerberos / GSSAPI integrated authentication on Unix (`libgssapi`) | |
| `sspi-rs` | Pure-Rust Windows-style NTLM/SSPI authentication on Unix (no Kerberos required) | |
| `all` | Curated full feature set using `native-tls` (convenience for testing/docs) | |

## Encryption, Trust & Authentication

- **Encryption levels:** `EncryptionLevel::Required` (default), `Strict` (TDS 8.0, TLS 1.2/1.3 + ALPN `tds/8.0`), `Off`, and `NotSupported`.
- **Server trust:** OS trust store by default; layer additional CAs with `Config::trust_cert_ca(path)` (multi-cert PEM/DER, additive) or `Config::trust_cert_ca_bundle(bytes)` (in-memory PEM/DER), or select bundled Mozilla roots with `Config::trust_webpki_roots()` (`rustls-webpki-roots`). Override SNI/verification hostname with `Config::hostname_in_certificate(…)`, and present mutual-TLS client identities with `Config::client_certificate(…)` / `Config::client_certificate_pkcs12(…)`.
- **Authentication:** `AuthMethod::sql_server(user, password)`, `AuthMethod::windows(user, password)` (Windows SSPI or Unix `sspi-rs`), `AuthMethod::Integrated` (Windows SSPI or Unix `integrated-auth-gssapi`), and `AuthMethod::aad_token(token)` for Microsoft Entra ID / Azure AD.
- **Timeouts:** runtime-agnostic `Config::handshake_timeout(Some(…))` (default 15s) and `Config::command_timeout(Some(…))` (default 30s, per-token stall bound); pass `None` to disable either bound.

## Runtimes & Connection Pooling

Tiberius accepts any `AsyncRead + AsyncWrite + Unpin + Send` transport:

- **Tokio:** wrap `tokio::net::TcpStream` with `tokio_util::compat::TokioAsyncWriteCompatExt::compat_write()`.
- **smol:** pass `async_net::TcpStream` directly.

Connection pooling is intentionally delegated to ecosystem pool crates—[`bb8`](https://crates.io/crates/bb8), [`deadpool`](https://crates.io/crates/deadpool), or [`mobc`](https://crates.io/crates/mobc). See the [pooling guide](docs/GUIDE.md#connection-pooling) for a copy-pasteable `bb8` manager.

## SQL Server & TDS Compatibility

| Target | Status |
|---|---|
| SQL Server 2022, 2019, 2017 | Tested in CI (Linux containers & Windows) |
| Azure SQL Database & Managed Instance | Supported (`Encrypt=strict`, Entra ID / AAD tokens) |
| Azure SQL Edge | Tested in CI |
| SQL Server 2016 – 2005 | Supported via TDS 7.2 – 7.4 |

Protocol coverage spans **TDS 7.2 through 8.0**—see [`docs/TDS_COMPATIBILITY.md`](docs/TDS_COMPATIBILITY.md) for the full message, token, and type matrix.

## Documentation & Examples

- **[User Guide](docs/GUIDE.md)** — connecting, TLS, authentication, queries, bulk insert, stored procedures/TVPs, transactions, and pooling.
- **[API Reference](https://docs.rs/tiberius-ng)** — full rustdoc on docs.rs.
- **[Examples](examples/)** — runnable Tokio, bulk insert, named pipes, and Azure AD / Entra ID examples.
- **[TDS Compatibility Matrix](docs/TDS_COMPATIBILITY.md)** — detailed MS-TDS coverage.
- **[Changelog](CHANGELOG.md)** — release history and upgrade notes.

## Testing & Security

Run offline unit tests with `cargo test --lib`. To run the full integration suite against a local SQL Server container:

```bash
./docker/test-server.sh
export TIBERIUS_TEST_CONNECTION_STRING="server=tcp:localhost,1433;user=SA;password=<YourStrong@Passw0rd>;TrustServerCertificate=true"
cargo test --features all
```

Supply-chain security is enforced in CI with [`cargo-deny`](https://github.com/EmbarkStudios/cargo-deny) ([`deny.toml`](deny.toml)). Please report security vulnerabilities privately via [GitHub Security Advisories](https://github.com/MattJackson/tiberius-ng/security/advisories/new); see [SECURITY.md](SECURITY.md).

## Contributing

Contributions are welcome—see [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Open PRs against `dev`, and file bugs or feature requests on [GitHub Issues](https://github.com/MattJackson/tiberius-ng/issues).

## License

Dual-licensed under either [Apache-2.0](LICENSE-APACHE.txt) or [MIT](LICENSE-MIT.txt) at your option. Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in this project shall be dual-licensed as above, without any additional terms or conditions.

## Acknowledgements

Built on the foundation of the original [`tiberius`](https://github.com/tiberius-rs/tiberius) project and its many contributors.
