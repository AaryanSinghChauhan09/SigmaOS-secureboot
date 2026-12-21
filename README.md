# SigmaOS-secureboot

`sigmaos-secureboot` — enrol a Machine Owner Key and sign the
installed system's EFI binaries so Secure Boot can be re-enabled
safely.

- **Category:** Security
- **Language:** Bash

> Operates on an **installed** SigmaOS system (needs `/boot` ESP +
> bootloader). The live ISO itself is unsigned and cannot be
> Secure-Boot-signed after the fact — disable Secure Boot to run the
> live image.

## Commands

```sh
sigmaos-secureboot keys     # create a new MOK (one time)
sigmaos-secureboot enroll   # enrol the MOK into firmware (reboot required)
sigmaos-secureboot sign     # sign all detected EFI binaries
sigmaos-secureboot status   # show Secure Boot state
sigmaos-secureboot all      # keys -> sign -> instruct enrolment
```

## Build & Test

```sh
bash -n sigmaos-secureboot
./sigmaos-secureboot status
```

Part of the SigmaOS multi-repository component ecosystem.

## See Also

- [SigmaOS-tpm](https://github.com/AaryanSinghChauhan09/SigmaOS-tpm) - TPM 2.0 utility
- [SigmaOS-luks](https://github.com/AaryanSinghChauhan09/SigmaOS-luks) - LUKS disk encryption
- [SigmaOS-bootctl](https://github.com/AaryanSinghChauhan09/SigmaOS-bootctl) - Bootloader management
- [SigmaOS-sec-audit](https://github.com/AaryanSinghChauhan09/SigmaOS-sec-audit) - Security auditing
