# SigmaOS-secureboot Component Wiki

Secure Boot enrolment and EFI binary signing for installed SigmaOS systems

## Overview

SigmaOS-secureboot is a SigmaOS component. **Kind:** cli_tool · **Category:** sigmaos

**Provides:** `secureboot_management`

**Depends on:** `sigmaos-tpm`

**License:** GPL-3.0-or-later · **Maturity:** Stable

**Test evidence:** bash -n clean; operates on installed systems with ESP + bootloader

## Engineering principles

SigmaOS components follow fleet-wide rules: single responsibility,
fail-fast errors, secure defaults, SOLID/GRASP, DRY/KISS/YAGNI,
AAA + FIRST testing, SigmaOS identity only, GPL-3.0-or-later, and
`#![forbid(unsafe_code)]` outside kernel/driver modules.

## Development & verification

Run the build/test/lint gates before committing:

```sh
bash -n sigmaos-secureboot
./sigmaos-secureboot --help
```

See `AGENTS.md` and `COMPONENT.toml` for the full contract and agent rules.

## Roadmap

**Next milestone:** automatic shim enrollment flow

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

- [Home](Home.md)
- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet registry and hub

---

*This page summarizes registry metadata; implementation details are established from the component repository's source, CI, and release evidence.*
