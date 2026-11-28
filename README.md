# template-rust-library

[![version](https://raw.githubusercontent.com/flowscripter/template-rust-library/badges/version.svg)](https://github.com/flowscripter/template-rust-library/releases)
[![build](https://github.com/flowscripter/template-rust-library/actions/workflows/release-rust-library.yml/badge.svg?branch=main)](https://github.com/flowscripter/template-rust-library/actions/workflows/release-rust-library.yml)
[![coverage](https://raw.githubusercontent.com/flowscripter/template-rust-library/badges/coverage.svg)](https://github.com/flowscripter/template-rust-library/actions/workflows/release-rust-library.yml?query=branch%3Amain)
[![license](https://raw.githubusercontent.com/flowscripter/template-rust-library/badges/license.svg)](https://github.com/flowscripter/template-rust-library/blob/main/LICENSE)

> Project template for a Rust library

## Project Template Usage

1. Use as a
   [template](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/creating-a-repository-from-a-template)
   to create a new repository.
2. Update links and references in `README.md`.

## Cargo Crate Usage

```toml
[dependencies]
flowscripter_template_rust_library = "^1"
```

## Development

Build: `cargo build`

Test: `cargo test`

Coverage: CI runs the tests with `-Cinstrument-coverage` on nightly and
`grcov` writes `coverage.lcov`. PRs must keep total and patch line coverage at
or above the org default of 80%.

Format: `cargo fmt`

## Documentation

### Overview

Sample mermaid diagram to test rendering in markdown:

```mermaid
classDiagram
    Foo <|-- Bar
```

### API

Link to auto-generated API docs:

[API Documentation](https://docs.rs/flowscripter_template_rust_library)

## Design Records

- [Architecture decision records](design/adr/) for decisions specific to this repo
- [Change specs and plans](design/changes/) from the agentic development workflow

## License

MIT © Flowscripter

