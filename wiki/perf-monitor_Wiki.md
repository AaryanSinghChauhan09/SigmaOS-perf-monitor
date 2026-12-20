# SigmaOS-perf-monitor Component Wiki

Live system performance monitor — CPU/mem/swap/GPU/temp/top-procs, refresh loop, --once and --json modes (Mission Center/btop-lite).

## Overview

SigmaOS-perf-monitor is a SigmaOS component. **Kind:** system_tool · **Category:** sigmaos

**Provides:** `performance_monitoring`

**Depends on:** (none)

**License:** GPL-3.0-or-later · **Maturity:** Stable

**Test evidence:** bash -n clean; --once/--json verified; cpu% delta correct across runs

## Engineering principles

SigmaOS components follow fleet-wide rules: single responsibility,
fail-fast errors, secure defaults, SOLID/GRASP, DRY/KISS/YAGNI,
AAA + FIRST testing, SigmaOS identity only, GPL-3.0-or-later, and
`#![forbid(unsafe_code)]` outside kernel/driver modules.

## Development & verification

Run the build/test/lint gates before committing:

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

See `AGENTS.md` and `COMPONENT.toml` for the full contract and agent rules.

## See Also

- [Home](Home.md)
- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet registry and hub

---

*This page summarizes registry metadata; implementation details are established from the component repository's source, CI, and release evidence.*
