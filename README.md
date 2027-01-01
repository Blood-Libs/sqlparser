# `sqlparser` — Multi-Dialect SQL Lexer, Parser, AST, Formatter & Analyzer for Blood

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/sqlparser/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/sqlparser/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/sqlparser@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/sqlparser/](https://blood-libs.github.io/sqlparser/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Parsers, Queries & Languages

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.852 ms | 5.560 ms | **Blood 6.53× faster** |
| WASM32 `Oz` gz | 56.8 KiB | 464.2 KiB | -88% |
| Native ELF / RSS | 379.1 KiB / 2216 KiB | 2575.5 KiB / 4588 KiB | -85% ELF |
| LLVM Tests | 54/54 passed (1.93s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) port of [`apache/datafusion-sqlparser-rs`](https://github.com/apache/datafusion-sqlparser-rs) (`v0.64.0`, Apache-2.0):

- **Zero capabilities (`caps: []`), zero `unsafe`, zero FFI** — deterministic and compatible with native targets and `wasm32-unknown-unknown`.
- **5 dialects:** `Generic`, `Ansi`, `PostgreSql`, `Sqlite`, `MySql`.
- **Pratt expression parser + recursive-descent statement parser** with recursion guard (`MAX_RECURSION_DEPTH = 128`).
- **Exact `(line, column, offset)` spans** on every token and every tokenizer/parser error.
- **Canonical round-trip formatter (`to_sql()`)** verified by `parse(to_sql(ast)) == ast` across all dialects.
- **AST visitors and static analysis** (`extract_tables`, `extract_cte_names`, `has_select_star`, `has_unfiltered_dml`, `extract_placeholders`, `analyze`).

## Installation

Add via Blood package manager (local path or Git):

```blood
Package {
    name: "my_app"
    deps: [
        Dep { name: "sqlparser", source: .Git { url: "https://github.com/Blood-Libs/sqlparser.git", tag: "v0.2.0" }, caps: [] }
    ]
}
```

Or via CLI once published to a Git repository:

```sh
blood pkg add <git-url>@<tag-or-rev>
```

## Quick Examples

### Parse, inspect, and round-trip SQL

```blood
let sql: str = r"SELECT id, data ->> 'name' AS name FROM users WHERE active = true AND id = $1 LIMIT 10"
let stmt: sqlparser.Statement = sqlparser.parse_statement(.PostgreSql, sql)?
assert stmt.to_sql() == sql
```

### Multi-statement scripts

```blood
let stmts: Vec<sqlparser.Statement> = sqlparser.parse_sql(
    .Sqlite,
    "BEGIN IMMEDIATE; INSERT OR REPLACE INTO kv (k, v) VALUES (?1, ?2); COMMIT;",
)?
assert stmts.len() == 3
```

### Static SQL analysis & safety checks

```blood
let stmt: sqlparser.Statement = sqlparser.parse_statement(
    .PostgreSql,
    r"WITH recent AS (SELECT user_id FROM orders WHERE created_at > $1) SELECT * FROM users AS u JOIN recent AS r ON u.id = r.user_id",
)?
let report: sqlparser.AnalysisReport = sqlparser.analyze(stmt)
// report.tables == ["orders", "users"] (CTE `recent` automatically excluded)
// report.cte_names == ["recent"]
// report.placeholders == ["$1"]
// report.has_select_star == true
// report.unfiltered_delete == false
```

### Custom AST visitors

```blood
let bin_ops: u64 = 0
sqlparser.visit_expressions(stmt) { expr =>
    if expr is .BinaryOp { .. } {
        bin_ops += 1
    }
}
```

## Dialect Matrix

| Feature | `Generic` | `Ansi` | `PostgreSql` | `Sqlite` | `MySql` |
|---|:---:|:---:|:---:|:---:|:---:|
| `"quoted"` identifiers | yes | yes | yes | yes | no (`"str"`) |
| `` `backtick` `` identifiers | yes | no | no | yes | yes |
| `[bracket]` identifiers | no (`[idx]`) | no (`[idx]`) | no (`[idx]`) | yes | no |
| `'...'` with `''` escape | yes | yes | yes | yes | yes |
| Backslash escape in `'...'` | no | no | no | no | yes |
| `E'...'` escape strings | yes | no | yes | no | no |
| `$$...$$` / `$tag$...$tag$` | yes | no | yes | no | no |
| Nested `/* /* */ */` comments | yes | yes | yes | no | no |
| `#` single-line comments | no | no | no | no | yes |
| Placeholders (`?`, `?1`, `$1`, `:name`, `@name`) | all | `?`, `:name`, `@name` | all | all | `?`, `:name`, `@name` |
| `x::TYPE` cast | yes | no | yes | no | no |
| `ILIKE` | yes | no | yes | no | no |
| JSON operators (`->`, `->>`, `#>`, `#>>`, `@>`, `<@`, `?`, `?&`, `?|`, `#-`) | yes | yes | yes | yes | yes |
| `ON CONFLICT ... DO UPDATE/NOTHING` | yes | no | yes | yes | no |
| `ON DUPLICATE KEY UPDATE` | yes | no | no | no | yes |
| `RETURNING ...` | yes | no | yes | yes | no |
| `LIMIT offset, count` | yes | no | no | yes | yes |
| `DIV`, `<=>`, `&&` (AND), unary `!` | `DIV`, `<=>`, `!` | `<=>` | `<=>` | `<=>` | all |
| `GLOB`, `MATCH`, `REGEXP`, `ISNULL`, `NOTNULL` | yes | no | no | yes | no |
| Untyped `CREATE TABLE` columns | yes | no | no | yes | no |

## SQL Coverage vs Upstream (`apache/datafusion-sqlparser-rs` `0.64.0`)

| Area | Implemented |
|---|---|
| **Tokenizer** | Case-insensitive keywords (231 keywords), dialect-aware delimited identifiers, single/double/escaped/dollar-quoted/hex/national strings, int/float/scientific/hex/underscore numbers, `?`/`?N`/`$N`/`:name`/`@name` placeholders, `--`/`#`/nested `/* */` comments, exact `(line, col, offset)` spans |
| **Queries (`SELECT`)** | `WITH [RECURSIVE]` CTEs (column lists, `[NOT] MATERIALIZED`), `DISTINCT`, `DISTINCT ON (...)`, projections/aliases/wildcards, `FROM`, subqueries, `LATERAL`, nested joins, `JOIN`/`INNER`/`LEFT`/`RIGHT`/`FULL`/`CROSS`/`NATURAL` with `ON`/`USING`, `WHERE`, `GROUP BY [ALL]`, `HAVING`, `WINDOW` + `OVER (PARTITION BY ... ORDER BY ... ROWS/RANGE/GROUPS ...)`, `QUALIFY`, `UNION`/`INTERSECT`/`EXCEPT` (`ALL`/`DISTINCT`), `ORDER BY` (`ASC`/`DESC`, `NULLS FIRST/LAST`), `LIMIT`/`OFFSET`/`FETCH`, `FOR UPDATE`/`FOR SHARE` (`OF`, `NOWAIT`, `SKIP LOCKED`), standalone `VALUES` |
| **Expressions (Pratt)** | Full dialect precedence, arithmetic/bitwise/comparison/logical, `IS [NOT] NULL/TRUE/FALSE/UNKNOWN/DISTINCT FROM`, `[NOT] IN` (list & subquery), `[NOT] BETWEEN`, `[NOT] LIKE`/`ILIKE`/`SIMILAR TO` (`ESCAPE`), `[NOT] EXISTS`, `CASE [expr] WHEN ... THEN ... ELSE ... END`, `CAST(x AS T)` & `x::T`, JSON operators (`->`, `->>`, `#>`, `#>>`, `@>`, `<@`, `?`, `?&`, `?|`, `#-`), tuples, `ARRAY[...]`/`ARRAY(subquery)`/subscripts, `EXTRACT`, `INTERVAL`, `FILTER (WHERE ...)`, `TRIM`, `SUBSTRING`, `POSITION`, `COLLATE`, `AT TIME ZONE`, typed date/time literals, `ANY`/`SOME`/`ALL`, named function arguments (`=>`), aggregate `ORDER BY` |
| **DML** | `INSERT` (`VALUES`, `SELECT`, `DEFAULT VALUES`, `OR REPLACE/IGNORE/ABORT/FAIL/ROLLBACK`, `IGNORE`, `REPLACE INTO`, `ON CONFLICT ... DO NOTHING / DO UPDATE SET ... WHERE ...`, `ON DUPLICATE KEY UPDATE`, `RETURNING`), `UPDATE` (`SET`, `FROM`, `WHERE`, `ORDER BY`, `LIMIT`, `RETURNING`), `DELETE` (`FROM`, `USING`, `WHERE`, `ORDER BY`, `LIMIT`, `RETURNING`), writable CTEs (`WITH ... INSERT/UPDATE/DELETE`) |
| **DDL & Control** | `CREATE [TEMPORARY] TABLE [IF NOT EXISTS]` (column defs, types, `PRIMARY KEY`, `NOT NULL`, `NULL`, `UNIQUE`, `DEFAULT`, `CHECK`, `REFERENCES ... ON DELETE/UPDATE`, `AUTO_INCREMENT`/`AUTOINCREMENT`, `GENERATED ... AS (...) STORED/VIRTUAL`, `GENERATED ... AS IDENTITY`, `COLLATE`, table constraints, `AS query`), `CREATE [UNIQUE] INDEX [CONCURRENTLY] [IF NOT EXISTS] ... [USING ...] (...) [WHERE ...]`, `ALTER TABLE` (`ADD`/`DROP`/`RENAME` columns/constraints/table), `DROP TABLE/VIEW/MATERIALIZED VIEW/INDEX`, `CREATE [OR REPLACE] [TEMPORARY] [MATERIALIZED] VIEW`, `BEGIN`/`START TRANSACTION`/`COMMIT`/`ROLLBACK`/`SAVEPOINT`/`RELEASE SAVEPOINT`, `EXPLAIN [QUERY PLAN | ANALYZE | VERBOSE | FORMAT]` |
| **Analysis & Visitors** | `visit_expressions`, `visit_relations`, `visit_selects`, `extract_tables` (CTE-aware, deduplicated via `std.BTreeSet`), `extract_cte_names`, `has_select_star` (ignores `COUNT(*)`), `has_unfiltered_delete`, `has_unfiltered_update`, `has_unfiltered_dml`, `extract_placeholders`, `analyze` -> `AnalysisReport` |

## Architecture & Files

- [`package.blood`](package.blood) — pure package manifest (`caps: []`)
- [`span.blood`](span.blood) — `Location`, `Span`, `ErrorKind`, `Error`
- [`dialect.blood`](dialect.blood) — `Dialect`, `Precedence`, per-dialect capability and precedence methods
- [`keywords.blood`](keywords.blood) — 231 SQL keywords and case-insensitive lookup
- [`tokenizer.blood`](tokenizer.blood) — multi-dialect lexer with span tracking
- [`ast.blood`](ast.blood) — full recursive SQL AST (`@derive(Eq, Show)`)
- [`format.blood`](format.blood) — canonical round-trip SQL formatter (`to_sql()`)
- [`parser.blood`](parser.blood) — `Parser` core, identifier/data-type parsing, recursion guard, statement dispatch
- [`parser_expr.blood`](parser_expr.blood) — Pratt expression parser
- [`parser_query.blood`](parser_query.blood) — `SELECT`, CTE, `JOIN`, `WINDOW`, set operations, `LIMIT`/`OFFSET`, `FOR UPDATE`
- [`parser_dml_ddl.blood`](parser_dml_ddl.blood) — `INSERT`, `UPDATE`, `DELETE`, DDL, transactions, `EXPLAIN`
- [`analyze.blood`](analyze.blood) — AST visitors and static analysis helpers
- `*_tests.blood` — 7 test modules (51 tests, 100+ verified queries across all 5 dialects)

## Known Limitations (Explicit Phase-2 Scope)

- Additional upstream vendor dialects (`BigQuery`, `Snowflake`, `ClickHouse`, `DuckDB`, `MsSql`, `Oracle`, `Hive`, `Redshift`, `Databricks`, `Spark`, `Teradata`) are not included in v1 (core focus is `Generic`, `Ansi`, `PostgreSql`, `Sqlite`, `MySql`).
- Administrative/DCL statements (`GRANT`, `REVOKE`, `SET`, `SHOW`, `COPY`, `MERGE`, `CREATE TRIGGER`, `CREATE FUNCTION`, `VACUUM`, `PRAGMA`) and MySQL table engine options (`ENGINE=InnoDB ...`) are out of scope for v1.
- Comments are skipped by the tokenizer rather than attached to AST nodes.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `apache/datafusion-sqlparser-rs` 0.64.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`3399852600299746296`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Tokenize and parse 180 PostgreSQL queries (102 KiB: `WITH RECURSIVE`, multi-`JOIN`, `WINDOW OVER`, subqueries, `CASE`, `INSERT ... ON CONFLICT`, `UPDATE ... FROM`, `DELETE`, `CREATE TABLE`).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.852 ms/call | 5.560 ms/call | **Blood 6.53× faster** |
| **`v0.1.0` → `v0.2.0` speedup** | `1.383 ms` → **`0.852 ms`** | — | **1.62× faster** (1.73× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2216 KiB | 4588 KiB | -52% |
| **Native ELF binary** (stripped release) | 379.1 KiB | 2575.5 KiB | -85% |
| **Release build time** (cold) | 2.1s | 28.4s | 13.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.563 ms/call | 6.746 ms/call | **Blood 4.32× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 331.2 KiB / **89.5 KiB** | 2699.8 KiB / 729.5 KiB | -88% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 148.7 KiB / **56.8 KiB** | 1345.2 KiB / 464.2 KiB | -88% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=54 executed=54 passed=54 failed=0 skipped=0 refused=0` (1.93s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, packed SWAR `& 0xDF` matching for all 226 keywords, a 256-byte LUT + SIMD lexer, and a zero-clone parser pushed Blood to `0.852 ms` — **6.53× faster natively** and **4.32× faster in WASM32**, with 88% smaller `Oz` gzipped WASM (`56.8 KiB` vs `464.2 KiB`) and 52% lower RSS. Caveat: `datafusion-sqlparser-rs` supports >15 dialects (Snowflake, BigQuery, Hive, DuckDB, etc.), while this package targets PostgreSQL/ANSI/Generic/MySQL/SQLite with a compact AST.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Attribution

Licensed under the **Apache License, Version 2.0** ([`LICENSE`](LICENSE)). See [`NOTICE.md`](NOTICE.md) for upstream attribution to Apache DataFusion `sqlparser-rs`.
