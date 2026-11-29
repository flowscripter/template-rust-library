# template-rust-library

Project template for a Rust library. Repos made from it inherit its README, workflows and tests.

## Commands

- Build: `cargo build`
- Test: `cargo test`
- Format: `cargo fmt` (check with `cargo fmt --check`)
- Lint: `cargo clippy` and `cargo audit`, as CI runs them
- Coverage as CI runs it: `RUSTFLAGS=-Cinstrument-coverage LLVM_PROFILE_FILE="%p-%m.profraw" cargo +nightly test`, then `RUSTUP_TOOLCHAIN=nightly grcov . --binary-path ./target/debug -s . -t lcov --branch -o ./coverage.lcov` (needs `cargo install grcov` and the nightly `llvm-tools-preview` component).

## Badges and Coverage

README badges (version, coverage, license) are SVGs served from this repo's orphan `badges` branch, written on each release by the shared `release-rust-library.yml`; build uses GitHub's workflow badge. The coverage gate uses the org default thresholds (no `with:` block in `validate-rust-library-pr.yml`), so keep line coverage at or above 80% (currently 100%, 9/9 lines).
