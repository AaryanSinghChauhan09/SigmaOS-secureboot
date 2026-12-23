# SigmaOS-secureboot

Secure Boot enrolment and EFI binary signing for installed SigmaOS systems

## Overview

`SigmaOS-secureboot` — Secure Boot enrolment and EFI binary signing for installed SigmaOS systems. It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## Debian-Track Readiness (Debian/Mint-style stability)

Secure Boot enrolment works with Debian's signed shim/grub/kernel chain
(on trixie) — no custom kernel re-signing:

- [ ] Secure Boot enrolment via Debian's signed shim/grub/kernel chain (no custom kernel re-signing).
- [ ] EFI binary signing for installed SigmaOS systems with ESP + bootloader present.
- [ ] `sigmaos-secureboot` ships as a `sigmaos-*` `.deb` in `trixie-sigmaos` overlay with signed publish via `SigmaOS-pkgs-deb`.

## Maintenance & R&D (Debian-like stability)

- Track Debian `shim`/`grub`/`linux` Secure Boot stable updates and backport safe enrolment semantics compatible with SigmaOS identity.
- Maintain a compatibility matrix: every secureboot command vs. Debian reference behavior, with exit-code fidelity notes.
- Regression watch: run enrolment/signing tests on every Debian point release in CI; record results in `wiki/Regression-matrix.md`.
- Research: MOK (Machine Owner Key) management and automated shim enrollment flow.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
