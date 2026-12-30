# Changelog

All notable changes to `sqlparser` are documented in this file.

## [0.2.0] - 2026-12-30

### Performance
- **Zero-Allocation SWAR Keyword Lookup (`keywords.blood`):**
  - Added `lookup_keyword_bytes([u8]) -> Keyword` dispatching by byte length (`2..=15`) and packed little-endian `u16`/`u32`/`u64` SWAR `& 0xDF` case-folding for all 226 pure-alpha SQL keywords, plus exact `std.bytes.eq_ignore_ascii_case` verification for underscore keywords (`AUTO_INCREMENT`, `TIMEZONE_HOUR`, `TIMEZONE_MINUTE`).
  - Eliminated per-identifier `to_ascii_upper()` string allocation and 230-arm string matching, reducing both runtime overhead and WASM `.rodata`/code size.
  - Optimized `to_ascii_upper` with a single-pass scan and bulk `push_bytes` prefix copy.
- **256-Byte LUT & SIMD Tokenizer (`tokenizer.blood`):**
  - Eliminated upfront `sql.clone()` and per-byte owned `str.byte()` dispatch by borrowing `bs: [u8] = sql` directly across a compact `@derive(Copy)` `Lexer`.
  - Added a compile-time 256-byte `LEX_LUT` bitmask table for single-load whitespace, digit, hex, and dialect-aware identifier classification, with tight ASCII identifier loops and batched column updates.
  - Added SIMD `std.bytes.find_byte` / `find_byte2` / `find` / `find_non_ascii` scanning for single-quoted strings, delimited identifiers, dollar-quoted strings, line comments (`--` / `#`), and nested block comments (`/* ... */`).
  - Added zero-`Bytes` direct slice fast paths for unescaped strings, unescaped delimited identifiers, numbers without `_` separators, and identifiers, plus pre-sized `Vec<TokenWithSpan>` capacity estimation.
- **Zero-Clone Parser Navigation & Single-Match Dispatch (`parser.blood`, `parser_expr.blood`, `parser_query.blood`, `parser_dml_ddl.blood`, `dialect.blood`):**
  - Added `@inline` zero-clone `p_advance` and specialized punctuation consumers (`p_consume_comma`, `p_consume_period`, `p_consume_lparen`, `p_consume_rparen`, `p_consume_semicolon`, `p_expect_lparen`, `p_expect_rparen`), eliminating discarded `TokenWithSpan.clone()` calls across `parse_keyword`, `consume_token`, `expect_keyword`, `expect_token`, `parse_prefix`, `parse_infix`, `parse_data_type`, `parse_literal_u64`, and `p_parse_datetime_field`.
  - Replaced speculative `Vec<Ident>` allocation + backtracking in `parse_function_arg_expr` with zero-allocation lookahead (`is_qualified_wildcard_ahead`), and avoided single-element `parts` cloning in `parse_ident_or_function`.
  - Replaced sequential 16-branch keyword probing in `parse_infix` and 7-branch probing in `parse_join` with single jump-table `match` dispatches; added zero-alloc `TIMESTAMPTZ`/`TIMETZ` matching, pre-sized AST vectors (`stmts`, `projection`, `from`, `columns`, `assignments`, `args`), move-out `stmts.pop()` in `parse_statement`, and `@inline` annotations on `Dialect.prec_value` and dialect feature flags.

### Infrastructure & Testing
- Added GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, VM + native tests, `blood lint`, and purity audit (`caps: []`, `0 unsafe`).
- Added v0.2.0 regression tests covering exhaustive SWAR keyword matching (all lengths 2..15, mixed case, non-ASCII, and `0x7F` non-collision with `_`), SIMD string/comment/dollar-quote multiline & UTF-8 span accuracy, number underscore fast/slow paths, zero-backtrack qualified wildcard function arguments, `TIMESTAMPTZ`/`TIMETZ` casts, and single-match infix/join/DDL dispatch.

## [0.1.0] - 2026-12-29

### Added
- Initial pure-Blood (`caps: []`, `0 unsafe`) multi-dialect SQL parser (`Generic`, `ANSI`, `PostgreSQL`, `SQLite`, `MySQL`) targeting Blood `v0.0.26` (native x86_64/arm64 and freestanding `wasm32-unknown-unknown`).
- Tokenizer with exact `(line, column, offset)` spans, nested block comments, escape/dollar/hex/national strings, placeholders, and PostgreSQL JSONB/regex operators.
- Pratt + recursive-descent parser with `MAX_RECURSION_DEPTH = 128` covering CTEs, set operations, joins, windows/frames, `INSERT`/`UPDATE`/`DELETE` (`ON CONFLICT`, `ON DUPLICATE KEY UPDATE`, `RETURNING`), `CREATE`/`ALTER`/`DROP`, transactions, and `EXPLAIN`.
- Canonical round-trip SQL formatter (`format.blood`) and AST visitor/analysis utilities (`analyze.blood`).
