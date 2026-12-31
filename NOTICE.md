# NOTICE

`codeowners` (`Blood-Libs/codeowners`) is an independent, clean-room pure Blood implementation
of the GitHub and GitLab `CODEOWNERS` specifications, featuring a zero-allocation streaming line
and owner tokenizer (`CodeownersLineIter`, `OwnerTokenIter`), a linear/two-pointer anti-ReDoS
zero-allocation pattern engine (`pattern_matches`, `analyze_pattern`, `pattern_matches_compiled`),
a single-pass streaming resolver (`owners_of_streaming`), a cache-aligned compiled/indexed
last-match-wins resolver (`Owners`, `index_codeowners_into`, `resolve_indexed`) with GitLab
multi-section support (`Owners.resolve_gitlab`), a static rule linter (`validate_codeowners`),
and a canonical round-trip writer (`CodeownersWriter`, `to_codeowners`).

## Upstream Reference Studied

- **Project:** `softprops/codeowners` (crate `codeowners` `0.1.3`)
  - **Repository:** <https://github.com/softprops/codeowners>
  - **Crate Version / Commit SHA studied:** crates.io `0.1.3` (checksum `5665cbdc903baba1521d6fca5e024f1faeaebd0e02a555c13564aab010d07ebf`), GitHub HEAD `e1bf125a2076fbacab73af310daac9a344aa95e5`
  - **Original Author:** Doug Tangren (`softprops`) and contributors
  - **Original Copyright:** Copyright (c) 2017–2019 Doug Tangren
  - **Original License:** MIT License (`MIT`)

## Specifications Implemented

- **GitHub `CODEOWNERS` Specification & `.gitignore` Pattern Semantics:**
  - Pattern wildcards (`*`, `**`, `?`, `[abc]`, `[a-z]`, `[!0-9]`, `[^0-9]`), root anchoring vs
    relative floating patterns, trailing `/` directory subtrees, trailing `/*` direct-children-only
    rules, implied owned children (`foo/bar` owning `foo/bar/baz.rs`), backslash escapes
    (`\ `, `\#`, `\\`, `\*`, `\?`), inline `#` comments, UTF-8 BOM stripping, last-match-wins
    precedence, unowned ownership-reset rules, and `@username` / `@org/team` / `email@domain` owners.
- **GitLab `CODEOWNERS` Extensions:**
  - Section headers `[SectionName]`, `[SectionName][N]` (minimum approvals), optional sections
    `^[OptionalSection]` / `^[OptionalSection][N]`, section default owners inherited by ownerless
    rules, case-insensitive section merging, and per-section last-match-wins resolution.

This repository contains no code copied verbatim from any upstream crate; all Blood source files
are original implementations written in Blood `v0.0.26` and licensed under the MIT License
(see `LICENSE`).
