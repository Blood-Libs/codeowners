# Changelog

All notable changes to `codeowners` (`Blood-Libs/codeowners`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Core Ranges, Errors, Dialects & Helpers (`error.blood`):**
  - `@derive(Copy, Eq, Show)` `Range`, `Span`, `Dialect` (`GitHub`, `GitLab`, `Softprops`),
    `CodeownersError`, and `ParseOptions` presets (`github()`, `gitlab()`, `softprops()`, `strict()`).
  - Zero-allocation ASCII/UTF-8 helpers (`decode_utf8_at`, `hash_ci_u32`, `bloom_bits`,
    `parse_ascii_u32`, case-sensitive and case-insensitive byte matching).
- **Owner & Pattern Models (`types.blood`):**
  - `Owner` (`Username`, `Team`, `Email`), `OwnerKind`, and 24-byte zero-alloc `OwnerView` with
    zero-alloc `classify_owner_bytes`.
  - 11-variant `PatternKind`, 40-byte `CompiledPatternMeta`, 56-byte cache-aligned `IndexedRule`,
    `IndexedSectionMeta`, `MatchView`, `Section`, `Rule`, `SectionMatch`, and `LintIssue`.
- **Anti-ReDoS Zero-Allocation Pattern Engine (`pattern.blood`):**
  - Full gitignore/CODEOWNERS pattern syntax (`*`, `**`, `?` UTF-8 aware, `[abc]` / `[a-z]` /
    `[!0-9]` / `[^0-9]`, `\ ` / `\#` / `\\` escapes, root anchoring, trailing `/`, direct-child
    `/*`, implied owned children).
  - Strictly linear/polynomial two-pointer segment & intra-segment matching with
    `DEFAULT_MAX_PATTERN_STEPS` cap and O(1) `PathSummary` + 64-bit directory-segment Bloom
    pre-filtering — 0 heap allocations proven.
- **Zero-Alloc Streaming & Indexed APIs (`stream.blood`):**
  - `@derive(Copy)` `CodeownersLineIter` and `OwnerTokenIter` with UTF-8 BOM stripping, LF/CRLF,
    escapes, inline `#` comments, and GitLab `[SectionName][N]` / `^[OptionalSection]` headers.
  - Single-pass `owners_of_streaming` / `owners_of_streaming_with` and stack/slice batch indexer
    `index_codeowners_into` / `resolve_indexed` — all proven at `@budget(max_heap_allocs: 0)`.
- **Compiled Resolver, GitLab Multi-Section & Linter (`parser.blood`):**
  - Flat-indexed `Owners` with `Owners.parse`, `Owners.parse_str`, `Owners.parse_with`, zero-alloc
    `Owners.resolve`, `Owners.owners_of`, and multi-section `Owners.resolve_gitlab`.
  - `validate_codeowners` / `validate_codeowners_with` reporting 8 `LintKind` diagnostics
    (`ShadowedRule`, `DuplicatePattern`, `UnownedReset`, `InvalidOwnerToken`, `InvalidPatternSyntax`,
    `UnsupportedNegation`, `DuplicateOwner`, `InvalidSectionHeader`).
- **Canonical Writer (`writer.blood`):**
  - `CodeownersWriter` and `to_codeowners` with canonical space/hash escaping and full GitHub &
    GitLab round-trip fidelity.
- **Verification Suite (`pattern_tests.blood`, `parser_tests.blood`, `property_tests.blood`):**
  - 38 BIR VM tests covering GitHub & GitLab specifications, upstream `softprops/codeowners` test
    parity, anti-ReDoS adversarial patterns, linter diagnostics, writer round-trips, 5
    `@budget(max_heap_allocs: 0)` proofs, `std.Tape` differential properties, and arbitrary-byte
    zero-trap fuzzing.
