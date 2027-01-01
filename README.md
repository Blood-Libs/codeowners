# `codeowners` — Pure Blood Zero-Alloc GitHub & GitLab CODEOWNERS Parser, Anti-ReDoS Matcher, Linter & Writer

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/codeowners/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/codeowners/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/codeowners@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/codeowners/](https://blood-libs.github.io/codeowners/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Text, Unicode & Templates

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.499 ms | 10.414 ms | **Blood 20.86× faster** |
| WASM32 `Oz` gz | 6.6 KiB | 157.0 KiB | -96% |
| Native ELF / RSS | 171.6 KiB / 1832 KiB | 1037.9 KiB / 3320 KiB | -83% ELF |
| LLVM Tests | 38/38 passed (0.98s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, sans-I/O, zero-allocation **GitHub & GitLab `CODEOWNERS`** implementation in pure
**Blood `v0.0.26`**, modeled on the official GitHub & GitLab `CODEOWNERS` specifications and
[`softprops/codeowners`](https://github.com/softprops/codeowners) (`0.1.3`, MIT).

## Capabilities & Scope

- **Anti-ReDoS Zero-Allocation Pattern Engine (`pattern.blood`):**
  - Full gitignore-style `CODEOWNERS` pattern grammar: `*`, `**` (`**/logs`, `a/**/b`,
    `/services/**`), `?` (UTF-8 scalar aware), `[abc]` / `[a-z]` / `[!0-9]` / `[^0-9]` character
    classes (with literal fallback on unclosed `[`), backslash escapes (`\ `, `\#`, `\\`, `\*`,
    `\?`), root anchoring vs floating patterns, trailing `/` directory subtrees, trailing `/*`
    direct-children-only rules, and implied owned children (`foo/bar` owning `foo/bar/baz.rs`).
  - Strictly polynomial / linear-time two-pointer segment & intra-segment matching (immune to
    exponential ReDoS backtracking) plus hard `DEFAULT_MAX_PATTERN_STEPS` cap.
  - Pre-classified into 11 `PatternKind` fast paths (`CatchAll`, `ExtAny`, `LiteralBasename`,
    `AnchoredExact`, `AnchoredDirPrefix`, `AnchoredDirDirect`, `AnchoredDirExt`, `AnyDirPrefix`,
    `AnyDirDirect`, `AnyDirExt`, `General`) with 56-byte cache-aligned `IndexedRule` descriptors
    and 64-bit directory-segment Bloom masks for 1-cycle fast rejection with 0 false negatives.
- **Zero-Allocation Streaming & Compiled Resolvers (`stream.blood`, `parser.blood`):**
  - `@derive(Copy)` streaming cursors `CodeownersLineIter` and `OwnerTokenIter` stripping UTF-8
    BOMs, handling LF/CRLF, escaped spaces `\ `, escaped hashes `\#`, inline `#` comments, and
    GitLab section headers.
  - `owners_of_streaming(bytes, path)` — single-pass last-match-wins resolver directly over `[u8]`
    with **0 heap allocations** (`@budget(max_heap_allocs: 0)` proven!).
  - `index_codeowners_into` + `resolve_indexed` — compiles and queries directly against
    caller-supplied fixed buffers with **0 heap allocations**.
  - `Owners.parse(bytes)` + `Owners.resolve(path)` — flat-indexed compiled model for thousands of
    queries with **0 heap allocations per query** (`@budget(max_heap_allocs: 0)` proven!), plus
    convenience `Owners.owners_of(path) -> Option<Vec<Owner>>`.
  - Three explicit dialects (`ParseOptions.github()`, `ParseOptions.gitlab()`,
    `ParseOptions.softprops()`, plus `ParseOptions.strict()`).
- **GitLab Sections (`[SectionName][N]` / `^[OptionalSection]`):**
  - Parses required `[Section]`, minimum approval counts `[Section][2]`, optional sections
    `^[OptionalSection][3]`, and section default owners inherited by ownerless rules.
  - Case-insensitive section merging and multi-section resolution (`Owners.resolve_gitlab(path)`)
    evaluating last-match-wins independently per section.
- **Static Linter & Diagnostics (`validate_codeowners`):**
  - Detects shadowed/unreachable rules (`ShadowedRule` from later `*` or enclosing `/dir/`),
    duplicate patterns within a section (`DuplicatePattern`), unowned ownership resets
    (`UnownedReset`), invalid owner tokens (`InvalidOwnerToken`), duplicate owners on the same
    line (`DuplicateOwner`), malformed patterns (`InvalidPatternSyntax`), unsupported `!`
    negation (`UnsupportedNegation`), and malformed GitLab headers (`InvalidSectionHeader`).
- **Canonical Writer (`writer.blood`):**
  - `CodeownersWriter` (`comment`, `blank_line`, `section`, `rule`, `rule_aligned`, `rule_raw`)
    and `to_codeowners(owners)` emitting round-trip-faithful `CODEOWNERS` files with proper
    `\ ` and `\#` escaping.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies
  (`std` only), zero filesystem or OS calls — compiles identically on native LLVM, BIR VM, and
  freestanding `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths:** `CodeownersLineIter`, `OwnerTokenIter`,
  `pattern_matches`, `owners_of_streaming`, `Owners.resolve`, and `index_codeowners_into` /
  `resolve_indexed` are verified at `@budget(max_heap_allocs: 0)` in the Blood BIR VM.
- **Property-tested & fuzz-hardened:** `std.Tape` differential equivalence proofs across
  compiled, indexed, and streaming resolvers, `CodeownersWriter` / `to_codeowners` round-trips,
  and arbitrary-byte zero-trap fuzzing.

## Installation

Add `codeowners` to your `package.blood`:

```blood
Package {
    name: "my_repo_bot"
    src: "."
    deps: [
        Dep { name: "codeowners", git: "https://github.com/Blood-Libs/codeowners", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Compiled Last-Match-Wins Resolution (Zero-Alloc Per Query)

```blood
let cfg: str = """
* @acme/platform
*.rs @alice @acme/rust
/services/billing/** @acme/billing billing@example.org
/docs/* docs@example.org
/vendor/
"""

let owners: codeowners.Owners = codeowners.Owners.parse_str(cfg)?
assert owners.owners_of("services/billing/src/ledger.rs")? == .Some([
    codeowners.Owner.Team { value: "@acme/billing" },
    codeowners.Owner.Email { value: "billing@example.org" },
])
// Explicit unowned reset clears ownership:
assert owners.owners_of("vendor/third_party/lib.rs")? == .Some([])
```

### Zero-Allocation Single-Pass Streaming Resolution (`@budget(max_heap_allocs: 0)`)

```blood
let cfg: str = "*.rs @alice\n/services/api/** @acme/api\n"
if codeowners.owners_of_streaming(cfg, "services/api/handler.rs") is .Some(m) {
    assert m.line == 2u64
}
```

### GitLab Multi-Section Resolution

```blood
let cfg: str = """
[Database][2] @acme/dba dba@example.org
*.sql

^[Optional QA] @acme/qa
**/tests/**
"""
let owners: codeowners.Owners = codeowners.Owners.parse_with(cfg, codeowners.ParseOptions.gitlab())?
let matches: Vec<codeowners.SectionMatch> = owners.resolve_gitlab("services/tests/01_init.sql")?
assert matches.len() == 2u64
```

### Static Linting & Canonical Writing

```blood
let issues: Vec<codeowners.LintIssue> = codeowners.validate_codeowners("/services/api/a.rs @alice\n/services/ @acme/api\n")
assert issues.len() == 1u64
assert issues[0u64].kind == .ShadowedRule

let w: codeowners.CodeownersWriter = codeowners.CodeownersWriter.new()
w.comment("Managed CODEOWNERS")
w.rule("*.rs", [codeowners.Owner.Username { value: "@alice" }])
w.rule("docs/my file.md", [codeowners.Owner.Email { value: "docs@example.org" }])
let text: str = w.finish()?
```

## Parity & Coverage vs `softprops/codeowners 0.1.3` + GitHub/GitLab Specs

| Feature | `softprops/codeowners 0.1.3` | Blood `codeowners` `0.1.0` | Notes |
|---|---|---|---|
| Owner kinds (`@user`, `@org/team`, `email@domain`) | Yes (3 `Regex`es) | Yes (zero-alloc byte classifier) | `Owner` + `@derive(Copy)` `OwnerView` |
| Last-match-wins & implied owned children | Yes | Yes | Reverse scan + O(1) fast paths |
| Globs `*`, `**`, `?`, `[abc]`/`[!0-9]` | Yes (`glob 0.2`) | Yes (anti-ReDoS two-pointer) | Linear/polynomial, 0 heap allocs |
| GitHub anchoring (`docs/*` anchored at root) | Floats (`**/docs/*`) | `Dialect.GitHub` + `Dialect.Softprops` | Exact parity in both modes |
| Escapes (`\ `, `\#`), inline `#` comments, UTF-8 BOM | No | Yes | Configurable via `ParseOptions` |
| Explicit unowned resets (`/vendor/`) | Yes (`Some([])`) | Yes (`owners_count == 0`) | Distinguished from unmatched `.None` |
| GitLab `[Section][N]` / `^[Optional]` + defaults | No | Yes (`Dialect.GitLab`, `resolve_gitlab`) | Case-insensitive section merging |
| Shadowed / unreachable / invalid rule linter | No | Yes (`validate_codeowners`) | 8 `LintKind` diagnostics |
| Zero-alloc streaming & indexed batch APIs | No | Yes (`@budget(max_heap_allocs: 0)`) | Proven in BIR VM |
| Canonical writer & round-trip serialization | No | Yes (`CodeownersWriter`, `to_codeowners`) | Escapes spaces & leading `#` |
| Filesystem `locate()` / `from_path()` | Yes (`std::fs`) | Sans-I/O by design (`caps: []`) | Freestanding WASM32 compatible |

## Limitations

- **Sans-I/O by design (`caps: []`):** This package deliberately performs zero filesystem I/O
  (no `locate()` / `from_path()`); callers read `CODEOWNERS`, `.github/CODEOWNERS`,
  `.gitlab/CODEOWNERS`, or `docs/CODEOWNERS` from disk, VFS, or memory and pass bytes directly.
- **Shadow detection scope:** `validate_codeowners` proves complete shadowing for identical
  patterns, catch-all `*`/`**`, and enclosing literal directory prefixes (`/dir/` and `dir/`);
  general arbitrary-glob set containment is intentionally not approximated to avoid false positives.

## Verification

```bash
blood check
blood lint
blood test --engine vm
blood test --engine native
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `codeowners` 0.1.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`7834151877032627567`), ABBA interleaving, and `5×` liveness gates. Full harness and all 237 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 235-codeowners Benchmark Workload (Monorepo CODEOWNERS Parsing & Last-Match-Wins Resolution)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.499 ms/call | 10.414 ms/call | **Blood 20.86× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1832 KiB | 3320 KiB | -45% |
| **Native ELF binary** (stripped release) | 171.6 KiB | 1037.9 KiB | -83% |
| **Release build time** (cold) | 2.9s | 8.7s | 3.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.559 ms/call | 16.095 ms/call | **Blood 28.81× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 22.3 KiB / **8.6 KiB** | 568.3 KiB / 184.8 KiB | -95% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 13.0 KiB / **6.6 KiB** | 447.6 KiB / 157.0 KiB | -96% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=38 executed=38 passed=38 failed=0 skipped=0 refused=0` (0.98s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 20.86× faster natively** (`0.499 ms` vs `10.414 ms`) and **Blood is 28.81× faster in WASM32** (-96% `Oz` gz), with `0 unsafe`, `caps: []`, -83% native ELF, and -45% Peak RSS.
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

## License

Licensed under the **MIT License** (see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md)).
