> **Archived:** I stopped development 2026-06-27. 

# Regxact

Regxact started as a regex safety layer for Rust: macros for common patterns (email, UUID, IPv4/IPv6, JWT, etc.), a builder API, test safety checkers, and a static analyzer meant to catch catastrophic-backtracking (ReDoS) patterns before they ever ran.

## Why I built it

Regex is one of software's most prevalent footguns. Malformed regex patterns have taken down large systems in the past, and most developers tend to copy regex from Google/StackOverflow/AI without fully understanding what they're pasting. The idea was to hand developers safe, pre-built pattern macros so they'd rarely touch raw regex, and to statically flag dangerous patterns for the cases where they did.

## Why I stopped

The premise didn't make sense for Rust, the language I built it for. The ReDoS checker was one of the main points of the project. It detected nested quantifiers and duplicate alternations, which can run in polynomial time under certain regex engines, but Rust's `regex` crate runs in linear time. It is immune to ReDoS, making the largest aspect of the project redundant.

On top of that, the "safer regex" niche already exists in other languages, like [recheck](https://makenowjust-labs.github.io/recheck/) for JavaScript, where ReDoS is a real concern because JS engines are capable of backtracking.

This meant there was no meaningful direction to take the project.

## What I built

- **`rx!` macro** — build a checked pattern, with optional `allow` overrides for flagged constructs.
- **Regex parser + tree** (`src/parser.rs`, `src/regex_tree.rs`) — My favorite part of the project, taking apart a regex string and breaking it down into language.
- **Builder API** (`src/builder.rs`) — construction, anchoring control (`unanchored()`) for testing.
- **Pattern macros** (`src/rx.rs`) — `Rx::email()`, `ipv4`, `ipv6`, `uuid`, `slug`, `hex_color`, `jwt`, `semver`, `date`, `time`.
- **Static analysis** (`src/analysis/`) — the (now redundant) backtracking heuristics.
- **Test Suite** (`src/test.rs/`) — Unit tests covering parser output, ReDoS detection, macro correctness and anchoring rules.
