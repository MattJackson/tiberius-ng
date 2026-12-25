# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

This is a maintained community fork of [`tiberius`](https://github.com/prisma/tiberius),
published on crates.io under the package name
[`tiberius-ng`](https://crates.io/crates/tiberius-ng). The library name remains
`tiberius`, so `use tiberius::…` code is unaffected. Entries up to and including
version 0.12.3 reflect the history of the upstream project prior to the fork.

## [Unreleased]

### Added

- **`Client::batch`**: runs a batch like `simple_query` and streams everything
  the server sends back for it, in order, as `BatchItem`s: result sets and rows,
  informational messages (`PRINT`, low-severity `RAISERROR`), every error with
  its line instead of only the first, row counts, and database and transaction
  changes. For tools that run what a user typed, such as SQL consoles.

## [0.14.0] - 2026-12-17

Full synchronization with upstream `tiberius` (`0.13.0` + post-`0.13.0` fixes)
while preserving all `tiberius-ng` features including per-connection rustls
crypto provider selection (`Config::tls_crypto_provider` and
`rustls-no-provider`).

### Breaking

- **Credentials stored as `secrecy::SecretString`.** SQL Server and Windows
  passwords, the AAD bearer token, and PKCS#12 bundle passwords are now stored
  as `secrecy::SecretString` instead of `zeroize::Zeroizing<String>`. They
  remain zeroized on drop and redacted in `Debug` (now `SecretBox<str>([REDACTED])`).
  `AuthMethod::AADToken` now wraps `SecretString`; callers constructing auth via
  `AuthMethod::aad_token` / `sql_server` / `windows` are unaffected, while code
  pattern-matching `AuthMethod::AADToken` directly must use
  `secrecy::ExposeSecret::expose_secret`.
- **Bounded default timeouts.** `Config::handshake_timeout` now defaults to 15s
  and `Config::command_timeout` defaults to 30s (matching ADO.NET defaults),
  replacing the previous unbounded waits. Pass `None` to either setter to wait
  indefinitely.
- **Additive CA trust configuration.** Repeated `Config::trust_cert_ca` calls
  now accumulate instead of replacing the previous path, and any CA file or
  in-memory bundle yielding zero usable certificates is a hard error on every
  TLS backend.
- **`BaseMetaDataColumn::table_name` field.** Added `pub table_name: Option<String>`
  on `BaseMetaDataColumn` for `text`/`ntext`/`image` bulk-load COLMETADATA
  encoding.
- **`ColumnFlag` bit positions.** Corrected `Computed` (`1 << 5`),
  `FixedLenClrType` (`1 << 8`), `SparseColumnSet` (`1 << 10`), and `Encrypted`
  (`1 << 11`) to match MS-TDS §2.2.7.4.

### Added

- **Unified TLS trust configuration**:
  - `Config::trust_cert_ca_bundle(bytes)` (and `ConfigBuilder` mirror) accepts
    in-memory PEM (single or multi-cert) or DER CA bundles across all three TLS
    backends.
  - `Config::trust_webpki_roots()` (and `ConfigBuilder` mirror) behind the new
    `rustls-webpki-roots` feature validates against Mozilla's compiled-in root
    store.
  - `Config::trust_cert_ca(path)` now accepts multi-certificate PEM files across
    all three TLS backends (`rustls`, `native-tls`, `vendored-openssl`).
  - `rustls` backend now honors a process-installed `CryptoProvider` (falling
    back to `aws-lc-rs` under `rustls`, or erroring under `rustls-no-provider`),
    negotiates rustls' default protocol versions (TLS 1.2 + TLS 1.3) when no
    explicit versions are chosen, and surfaces actionable diagnostics for
    certificate-validation failures (including `UnsupportedCertVersion`).
- **Timeouts**: `Config::handshake_timeout` and `Config::command_timeout` (plus
  getters and `ConfigBuilder` mirrors), backed by a runtime-agnostic timer.
- **Bulk-copy options & order hints**: `Client::bulk_insert_with_options`,
  `SqlBulkCopyOption`, `SqlBulkCopyOptions`, `SortOrder`, and `ColumnOrderHint`.
- **In-house ADO.NET connection-string parser**: handles values containing `=`
  (such as base64 passwords), `'…'` / `"…"` quoting with doubled quotes, and
  `{…}` brace quoting, plus actionable quoting hints on parse failures.
- **Legacy code pages & lossy decoding**:
  - Full CP437 and CP850 legacy code-page decoding.
  - Opt-in `Config::lossy_utf16_decoding` and `Config::lossy_codepage_decoding`
    (with getters and `ConfigBuilder` mirrors).
- **Test helper**: `Row::builder()` / `RowBuilder` for constructing `Row` values
  in unit tests.
- **`Command` / TVP getters**: `SqlTableData::rows()`, `SqlTableData::db_type()`,
  and `SqlTableDataRow::columns()`.
- **`#[derive(TableValueRow)]` (`tiberius-ng-macros` 0.2.0)**: supports owned
  non-`Copy` column fields (`String`, `Vec<u8>`, `XmlData`) via `.clone()` and
  emits spanned compile errors for malformed `#[colname]` attributes.

### Fixed

- **Bulk insert correctness & safety**: declare column collations in
  `INSERT BULK` (`sp_tablecollations_100`/`90`), emit `TableName` for
  `text`/`ntext`/`image` columns, encode `Numeric` -> `money`/`smallmoney`
  without `f64` precision loss, reject non-finite/out-of-range money values,
  roll back partial rows on mid-stream encoding failure, validate table and
  column identifiers, escape `]` in bracketed names, and treat
  `usUpdateable=unknown` as writeable.
- **Codec, protocol & security hardening**: reject malformed wire values and
  out-of-range date/time offsets instead of panicking or corrupting, length-bound
  the token stream, read packet-spanning values in bulk, reserve LOGIN7 and
  federated-auth buffers up front so secrets are never left in freed heap,
  reject encryption requests in no-TLS builds, fix `QueryStream::into_results`
  not to drop the first stream item, and match exact column names before the
  `r#` raw-identifier fallback.
- **rustls-webpki floor pin**: pin `rustls-webpki >= 0.103.13` under the rustls
  features to guard against `RUSTSEC-2026-0104`.

## [0.13.2] - 2026-11-25

### Added

- **`Config::tls_crypto_provider(provider, versions)`** (rustls backends):
  choose the rustls `CryptoProvider` and TLS protocol versions for one
  connection, for example a FIPS provider with TLS 1.3 under
  `EncryptionLevel::Strict`. Trust, host-name checks, client certificates,
  ALPN and TDS behave as before. A selection requires a verified, encrypted
  session: it is refused with `trust_cert()` or an encryption level other than
  `Required`/`Strict`, and that check is repeated when connecting. If the
  selected provider is in FIPS mode, the finished client configuration must be
  too.
- **`rustls-no-provider` feature**: the rustls backend without aws-lc-rs. The
  provider comes from `Config::tls_crypto_provider` or, when none is selected,
  the process default (`CryptoProvider::install_default`), with rustls' default
  protocol versions. `rustls` is unchanged: it now means
  `rustls-no-provider` plus aws-lc-rs, and connections without a selection
  still use aws-lc-rs over TLS 1.2.

**0.13.1 is a stable settling point** — the fork has cleared the
security advisories, worked through the upstream backlog, and hardened the
codebase (100% mutation score, ~93% line coverage against a live SQL Server in
CI). No further releases are planned in the immediate term; the crate is
considered stable for production use.

Bug reports and feature requests are welcome via
[GitHub Issues](https://github.com/MattJackson/tiberius-ng/issues); usage
questions and general discussion via
[Discussions](https://github.com/MattJackson/tiberius-ng/discussions). Fixes
that land will be documented here.

## [0.13.1] - 2026-08-30

A follow-up "polish" patch on top of the 0.13.0 release.

### Changed

- **Connection-string encryption now defaults to `Required`.** When an
  ADO.NET/JDBC connection string omits the `encrypt` keyword, the negotiated
  encryption level is now `Required` (matching `Config::default()` and modern
  ADO.NET's `Encrypt=Mandatory`) instead of `Off`. Opt out explicitly with
  `encrypt=false` (or `encrypt=DANGER_PLAINTEXT`). *Behavior change* for
  connection strings that relied on the previous plaintext default.

### Fixed

- **Read-side connection safety.** If a result stream is abandoned partway
  through (e.g. a cancelled `query`/`execute` future), `flush_stream` now
  poisons the connection when it cannot drain cleanly, so the connection fails
  fast on next use instead of being silently reused in an inconsistent state
  (complementing the send-side poisoning added in 0.13.0).

### Developer experience

- **`#[derive(TableValueRow)]`** now reports unsupported inputs (enums, unions,
  tuple/unit structs, multiple lifetimes) with a proper `compile_error!` at the
  offending span instead of panicking, and documents the supported column field
  types.
- **Mutation testing.** Added a sharded [cargo-mutants](https://mutants.rs)
  harness (`.cargo/mutants.toml`, `.github/workflows/mutants.yml`, and
  `scripts/mutants-ec2.sh` for on-demand EC2 fan-out) and closed the surviving
  mutants it found across the codec, config, numeric, result and row layers with
  new unit tests. Wire-serialization encoders, platform-specific FFI, and
  feature/`cfg`-divergent code that cannot be exercised by the offline unit
  suite are documented exclusions; the gate fails on any surviving mutant in the
  remaining logic. Several equivalent mutants were also removed by minor
  simplifications (e.g. `1 << 0` → `1`). The sweep reaches a **100% mutation
  score** (0 survivors) over the covered logic.
- **Coverage.** CI now measures line coverage with
  [`cargo-llvm-cov`](https://github.com/taiki-e/cargo-llvm-cov) against a live
  SQL Server 2022 container and publishes to Codecov (~93% lines). Added offline
  codec unit tests and a `transactions` integration suite (commit/rollback,
  explicit isolation levels) that piggybacks the existing CI SQL Server.
- **Lint hygiene.** `cargo clippy --features all --all-targets` is clean under
  `-D warnings`, including the test and example targets.

## [0.13.0] - 2026-08-29

First release of the actively-maintained community fork, by
[@MattJackson](https://github.com/MattJackson). Published on crates.io as
[`tiberius-ng`](https://crates.io/crates/tiberius-ng); the importable library
name is still `tiberius`, so downstream `use tiberius::…` code is unaffected —
only the dependency line changes:

```toml
tiberius = { package = "tiberius-ng", version = "0.13" }
```

This release clears the security advisories that were blocking adoption, works
through a large backlog of community pull requests (attributed below), fixes
long-standing bug reports, and substantially extends TDS protocol coverage
(TDS 7.1 through 8.0). See [`docs/TDS_COMPATIBILITY.md`](docs/TDS_COMPATIBILITY.md).

### Security

- Upgraded the TLS stack (`tokio-rustls` 0.24 → 0.26, `rustls` 0.21 → 0.23),
  clearing **RUSTSEC-2026-0098/-0099/-0104** and unblocking `cargo audit` /
  `cargo deny`. From upstream #419 by [@jakewimmer](https://github.com/jakewimmer).
  Fixes #417, #428.
- Zeroize SQL authentication password buffers before/after the login exchange.
  From #411 by [@lstkz](https://github.com/lstkz).
- Added a `cargo-deny` supply-chain gate (`deny.toml` + Security-audit workflow)
  and a Codecov coverage workflow; enforced in CI on every push/PR.
- **Untrusted-input hardening (multi-round code audit).** Malformed or hostile
  server responses can no longer panic, overflow, hang or exhaust memory in the
  decoders: bounded the "unknown length" PLP accumulator and SESSIONSTATE /
  ALTMETADATA / ORDER allocations; rejected out-of-range `decimal`/`numeric`
  magnitudes, `datetime`/`datetimeoffset` values and negotiated packet sizes;
  guarded the SQL-Browser (SSRP) reply parser; and made the `time`/`chrono`
  conversions and the rustls native-root loader return errors instead of
  panicking. A cancelled multi-packet write now poisons the connection so it
  fails cleanly rather than desyncing the wire.

### Added — connectivity & protocol

- **TDS 8.0 "strict" encryption** (`EncryptionLevel::Strict`, TLS-before-prelogin
  with the `tds/8.0` ALPN), plus `Config::hostname_in_certificate()` and
  `Config::client_name()`. Adapted from #413 by [@olback](https://github.com/olback).
  Fixes #412, #340, #414, #224.
- **SQL_VARIANT** reading (previously panicked, `todo!()`) and writing — full
  `sql_variant` parameter support, symmetric with the decoder.
- **CLR UDT**, **COLINFO**, **TABNAME**, **FEDAUTHINFO**, **SESSIONSTATE**, and
  **ALTMETADATA/ALTROW** (`COMPUTE BY`) token support.
- **Transaction Manager requests** (begin/commit/rollback) and the **Attention**
  signal for query cancellation.
- **`Client::column_metadata()`** exposing column type/size/precision/scale,
  nullability and identity flags. From #398 by [@etylermoss](https://github.com/etylermoss).
  Fixes #397, #217, #403.
- Emit PRELOGIN INSTOPT/TRACEID options.

### Added — API & types

- Optional **`serde`** feature: `Serialize`/`Deserialize` for the result types.
  From #416 by [@MukundaKatta](https://github.com/MukundaKatta). Fixes #115.
- **`ConfigBuilder`** for ergonomic `Config` construction. From #366 by
  [@LonerDan](https://github.com/LonerDan).
- **IN-list / 2100-parameter helpers.** From #429 by
  [@joelparkerhenderson](https://github.com/joelparkerhenderson). Fixes #157.
- `bulk_insert_columns()` to bulk-insert into a specified column list. From #359
  by [@NTmatter](https://github.com/NTmatter). Fixes #311.
- `packet_size` configuration for the LOGIN7 message. From #400 by
  [@johndauphine](https://github.com/johndauphine).
- `IntoSql` for `rust_decimal::Decimal` (#376 by [@esheppa](https://github.com/esheppa),
  fixes #401); more `ColumnData` conversion traits (#314) and `Row`→`ColumnData`
  / `TokenRow` accessors (#304, #331) by [@LazyDope](https://github.com/LazyDope)
  and [@lpj145](https://github.com/lpj145).
- `docker/test-server.sh` helper and a named-pipes connection example (#430, #132).

### Fixed

- Return an `Error` instead of **panicking** on unexpected server input across
  the TDS decoder, and when the server declines the requested encryption level.
  Fixes #424, #425.
- Corrected several protocol-conformance edges: the `date` TYPE_INFO no longer
  emits a spurious scale byte (which desynced bulk-load/TVP metadata after a
  `date` column); `ERROR`/`INFO` `LineNumber` is read with the correct
  TDS-7.2-versioned width; a typeless `NULL` column decodes consistently across
  the ROW and NBCROW paths; and a big-endian word-swap that corrupted large
  decimals on BE hosts was removed.
- Bounds-check column indexing so out-of-range `try_get` returns `Err`, not a
  panic (#211); match raw-identifier column names like `r#type` (#382).
- Fix a multiply-overflow panic decoding dates before 1900 (#316).
- Error at connect time when encryption is required but no TLS backend is
  compiled in (#305).
- Correct the swapped old/new values in `EnvChange` `Display` (#418); lower
  chatty per-connection/token logs from `info!` to `debug!` (#281).
- Convert SQL `smallint`/`Intn` into `i32` via `FromSql` (#263); coerce
  `DateTime2` → `datetime` for bulk insert under `tds73` (#298, from
  [@Geo-W](https://github.com/Geo-W); fixes #307, #373); coerce numerics into
  Money/SmallMoney and strings into NText/Text during bulk insert (#358, #352).
- Send the ReadOnly intent flag in LOGIN7 when `ApplicationIntent=ReadOnly` (#348).
- Fix the sign/padding of negative `Numeric` string formatting. From #390 by
  [@zuckschwerdt](https://github.com/zuckschwerdt). Fixes #368.
- Rescale `numeric`/`decimal` parameters to the target column scale (overflow-
  checked scale-up, round-half-away-from-zero scale-down) instead of panicking
  on a scale mismatch.
- Allow querying columns whose names are keywords such as `End` (#388, from
  [@cjordan](https://github.com/cjordan)).
- Improve `QueryStream::into_results` handling of empty results (#385, fixes #380);
  fix a header type for the SSPI response message (#351, from
  [@staticlibs](https://github.com/staticlibs)); correct an `occured` typo in an
  I/O error message (#423, from [@DucMinhNe](https://github.com/DucMinhNe)).

### Changed — tooling & housekeeping

- Rebranded to the maintained fork (`tiberius-ng` 0.13.0); repository, docs.rs,
  badges and metadata now point at
  [MattJackson/tiberius-ng](https://github.com/MattJackson/tiberius-ng).
- Modernized the GitHub Actions workflows (SHA-pinned actions); replaced the
  broken upstream security workflow; added Dependabot, issue/PR templates,
  `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, and `SECURITY.md`.
- Restructured CI around the `dev → qa → main` lifecycle: a fast lane on
  PRs/`dev` (lint, unit tests, one integration smoke) and the full UAT matrix on
  `qa` — SQL Server 2017/2019/2022/**2025** and Azure SQL Edge across every
  feature combination, plus Windows and macOS. Added a tag-triggered release
  workflow (verify → publish to crates.io → GitHub release) and Codecov coverage.
- Fixed the docs.rs build (use the `docsrs` cfg instead of a nightly-only `docs`
  feature) and cleared all `clippy -D warnings`.
- Modernized dependencies and added ~90 unit tests, roughly doubling coverage.
- Declared an MSRV of Rust 1.88 (`rust-version`) with a dedicated CI job, and
  added an advisory `cargo-semver-checks` job plus a `cargo-deny` license gate.

### Removed

- **Dropped async-std support.** The discontinued `async-std` runtime
  (RUSTSEC-2025-0052) is no longer a supported runtime: the
  `sql-browser-async-std` feature, its SQL Browser implementation, and the
  async-std example/tests are removed, eliminating `async-std` from the
  dependency graph entirely. Tiberius remains runtime-independent — use **tokio**
  or **smol** (or any `AsyncRead + AsyncWrite` transport). The internal
  dual-runtime test harness now exercises every integration test on tokio **and**
  smol. *Breaking* for downstreams using the `sql-browser-async-std` feature;
  switch to `sql-browser-tokio` or `sql-browser-smol`.

### Notes

- `0.13.0-alpha.1` was published to crates.io to claim the `tiberius-ng`
  package name ahead of this release.
- Deferred to a follow-up: client-certificate (mutual-TLS) authentication
  (upstream #413's client-cert portion), which needs a rebase onto the new TLS
  stack and live-server validation.

## [0.12.3]

- feat: improve column type accuracy (#347)
- fix: encoding of zero-length values for large varlen columns (#315)
- update tokio_rustls (#306)
- Allow iterating over the cells in a row. (#303)
- Send ReadOnlyIntent when ApplicationIntent=ReadOnly specified (#297)
- Replace encoding with encoding_rs (#285)
- Disable chrono's oldtime feature (#284)

## [0.12.2]

- Update connection-string crate to 0.2 (#286)

## [0.12.1]

- fix: bigdecimal conversion overflow (#271)
- Reduce futures crate dependency footprint (#270)

## [0.12.0]

- BREAKING: Correctly convert DateTimeOffset to/from database (#269)
  Please read the [issue](https://github.com/prisma/tiberius/issues/260)
  carefully before upgrading.

## [0.11.8]

- feat: improve column type info (#347)

## [0.11.7]

- chore: Update connection string to 0.2 (#286)

## [0.11.6]

- fix: bigdecimal conversion overflow (#271)

## [0.11.5]

- Close connection explicitly (#268)

## [0.11.4]

- Fix buffer overrun on finalize (#266)
- Correctly parse (local) server name (#259)

## [0.11.3]

- Cleanup TokenRow public API (#255)
- Fix null values in NBC rows (#253)

## [0.11.2]

- Fix error ordering (#248)

## [0.11.1]

- Don't load native roots for trust-all config (#243)
- Propagate errors correctly (#247)

## [0.11.0]

- BREAKING: bigdecimal crate upgraded to 0.3 major and has to be of
  the same major in other crates using Tiberius.
- Handle negative scale from a BigDecimal (#240)

## [0.10.0]

- BREAKING: uuid crate upgraded to 1.0 major and has to be of the same
  major in other crates using Tiberius.

## [0.9.5]

- Add fractional seconds precision for datetime2 (#235)

## [0.9.4]

- Fix SQL Browser response parsing error (#229)
- Bulk uploads (#227)

## [0.9.3]

- Enable SSL if using vendored-openssl feature (#225)

## [0.9.2]

- Allow statically linking against OpenSSL (#222)

## [0.9.1]

- Support AAD token authentication (#215)

## [0.9.0]

- (BREAKING) support rustls, switch between native-tls and rustls.
  the feature flag vendored-openssl is gone. instead if needing vendored TLS,
  use feature flag rustls

## [0.8.0]

- (BREAKING) fix: correctly decode null integers (#209)

## [0.7.3]

- Fixing an accidentally renamed time module, that would've been a breaking change.

## [0.7.2]

- Dynamic query interface (#196)
- Support for `time` 0.3.x (#201)
- Additional option to add custom-ca to root certificates (#203, thx @lostiniceland)

## [0.7.1]

- Support all pre-login tokens

## [0.7.0]

- Remove async-std from deps if using tokio
- show TokioAsyncWriteCompatExt in Client docs (#183)
- Upgrade to Rust edition 2021 (#180)

## [0.6.5]

- Constrain UUID features and optionalize winauth dependency (smaller binaries)

## [0.6.4]

- Use bundled bigint from bigdecimal

## [0.6.3]

- Bignum/bigint compilation problems fixed.

## [0.6.2]

- Improvement on waker calls. We used to wake the runtime too often, this should improve performance.

## [0.6.1]

- SQL Browser for the smol runtime.

## [0.6.0]

- Refactor stream handling to something more rusty (#166). This is a breaking
  change, if relying on the asynchronous stream handling of QueryResult. Please
  refer to the updated documentation.

## [0.5.16]

- Allow setting application name per connection (#161)

## [0.5.15]

- Split column decoding into modules (speeding up TEXT/NTEXT/IMAGE decoding a lot) (#153)

## [0.5.14]

- Handle collations for CHAR and TEXT values (#153)

## [0.5.13]

- Add Config parsing for "Integrated Security" (two words)
- Unified bitflag setup
- Correct default ports
- Update to enumflags2 0.7

## [0.5.12]

- Warnings should not affect metadata fetching (#139)

## [0.5.11]

- Fixing of all clippy warnings. This might have some performance benefits and
  might also fix some weird bugs in environments where we can't guarantee the
  evaluation order. (#136)
- Add info of LCID and sort id to colation errors (#138)

## [0.5.10]

- Remove a rogue `dbg!`

## [0.5.9]

- Set the `app_name` in LOGIN7 to `tiberius`. This allows connecting to servers
  that expect the value to not be empty (see issue #127).

## [0.5.8]

- Try out all resolved IP addresses (#124)

## [0.5.7]

- Set server name in the login packet (#122)

## [0.5.6]

- Fix for handling nullable values (#119 #121)

## [0.5.5] and [0.4.21]

Catastropichal build failures with feature flags fixed.

## [0.5.4] and [0.4.20]

Removed the tls feature flag to simplify dependencies. This means you will
always get a TLS-enabled build, and can disable it on runtime. This also means
we don't always compile async-std if wanting to use tokio, and so forth.

Fixes certain issues with vendored OpenSSL on macOS platforms too.

## [0.5.3]

Changed futures-codec2 to asynchronous-codec, due to former was yanked.

## [0.5.2] and [0.4.19]

Introducing working TLS support on macOS platforms.

Please read the issue:

https://github.com/prisma/tiberius/issues/65

## [0.5.1]

Internally upgrade bytes to 1.0. Should have no visible change to the apis.

## [0.5.0]

If using Tiberius with Tokio and SQL Browser, this PR will upgrade Tokio to 1.0.

0.4 branch will be updated for a short while if needed and until the ecosystem
has completely settled on Tokio 1.0.

## [0.4.18]

- Allow `databaseName` in connection string to define the database (#108)
- Implement reader functions for standard string data (#107)
- Fix a time conversion error (#106)

## [0.4.17]

- Fixing error swallowing with `simple_query` and MARS (#105)
- Fixing transaction descriptor reading (#105)
- Fixing envchange token reads (#105)

## [0.4.16]

- Handle all MARS results properly (#102)

## [0.4.14]

- Support alternatively `BigNumber` when dealing with numeric values.
- Document feature flags

## [0.4.13]

- Realizing UTF-16 works just fine with SQL Server. Reverting the UCS2, but
  still keeping the faster writes.

## [0.4.12]

*SKIP this, go directly to 0.4.13*

- A typo fix in README (#94)
- Faster string writes with better length handling. UCS2 for writes (#95).

## [0.4.11]

- Allow disabling TLS in connection string (#89)
- Use connection-string for ado.net parsing (#91)
- Handle JDBC connection strings (#92)

## [0.4.10]

- Handling nullable int values, fix for #78 (#80)
- Reflect tweaks to upstream libgssapi crate (#81)
- Skip default features in libgssapi (for macOS support)
- Handle env change Routing request (#87)

## [0.4.9]

- BREAKING: `AuthMethod::WindowsIntegrated` renamed to `AuthMethod::Integrated`.
- Use GSSAPI for IntegratedSecurity on Unix platforms
- Fix module docs for examples
- Make `packet_id` wrapping explicit
- Add DNS feature to Tokio

## [0.4.8]

- BREAKING: `ColumnData::I8(i8)` is now `ColumnData::U8(u8)` due to misunderstanding how `tinyint` works. (#71)
- Skip any received `done_rows` amounts and avoid creating extra resultsets (#67)
- Actually run the chrono tests (#72)
- Fix GUID byte ordering (#69)
- Fix null time/datetime2/datetimeoffset handling (#73)
- Null image data should be `Binary`, not `String`

## [0.4.7]

- Pass hostname to TLS handshake, allowing usage with AzureSQL using
  `TrustServerCertificate=no`
  ([#62](https://github.com/prisma/tiberius/pull/62))

## [0.4.5]

- Documenting type conversions and re-exporting chrono types
  ([#60](https://github.com/prisma/tiberius/pull/60))

## [0.4.4]

- Fixing multi-part table names in `IMAGE`, `TEXT` and `NTEXT` column metadata
  ([#58](https://github.com/prisma/tiberius/pull/58))

## [0.4.3]

- Starting transactions with `simple_query` now works without crashing
  ([#55](https://github.com/prisma/tiberius/pull/55))

## [0.4.2]

- Fixing old and wrong `ExecuteResult` docs
- Adding `rows_affected` method to `ExecuteResult`

## [0.4.1]

- Add all feature flags for docs.rs build

## [0.4.0]

- A complete rewrite from 0.3.0
- Not bound to Tokio anymore, independent of the runtime
- Support for many more types
- Async/await, futures 0.3

[Unreleased]: https://github.com/MattJackson/tiberius-ng/compare/v0.13.2...HEAD
[0.13.2]: https://github.com/MattJackson/tiberius-ng/compare/v0.13.1...v0.13.2
[0.13.1]: https://github.com/MattJackson/tiberius-ng/compare/v0.13.0...v0.13.1
[0.13.0]: https://github.com/MattJackson/tiberius-ng/compare/v0.12.3...v0.13.0
