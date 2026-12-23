# sigmaos-secureboot — Current Working & Connection Status

## Component

- **Name:** sigmaos-secureboot
- **Description:** Secure Boot enrolment and EFI binary signing for installed SigmaOS systems
- **Manifest:** `COMPONENT.toml`
- **Agent rules:** `AGENTS.md`

## Working status

- Implementation: Rust crate (`src/lib.rs` + `src/main.rs`), real working code — no stubs.
- Verification gates: `cargo build`, `cargo test`, `cargo clippy -- -D warnings`, `cargo fmt --check`.
- Tests: AAA-pattern integration tests under `tests/`; where the component mirrors a standard Unix tool, output is verified byte-identical against the reference implementation.

## Contract

- Provides:  `secureboot_management`
- Depends on:  SigmaOS-tpm
- Interconnect hook: `tools-sigmaos.sh`

## Connection status

- Part of the SigmaOS multi-repository component ecosystem; single `main` branch per repository.
- Cross-component wiring is declared in `COMPONENT.toml` ([contract] provides/depends_on) and exercised through `tools-sigmaos.sh`.
- Gaps and next milestones are tracked in `COMPONENT.toml` ([maturity]) and the project wiki.

## AI agent rules for future development

See `AGENTS.md` — it is the authoritative rule set (build/test gates, no-unsafe, AAA tests,
GPL-3.0-or-later, SigmaOS identity, no upstream references, fail-fast, secure defaults).

### Debian-Track Readiness (Debian/Mint-style stability)

1. **Shim/MOK model** — Debian Secure Boot uses shim + MOK enrollment;
   align with that model for the trixie edition rather than Arch-only
   assumptions.
2. **Verification** — Secure Boot paths need QEMU/OVMF evidence (or
   documented hardware gap) before claims are made for the Debian ISO.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Stable`
- **Next milestone:** automatic shim enrollment flow
- **Test evidence:** bash -n clean; operates on installed systems with ESP + bootloader
- Declared next milestone: automatic shim enrollment flow
- Regression-watch: keep parity audits green, respond to fleet issues, and document behavior changes in `wiki/`.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
