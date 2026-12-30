# Can Yazıcıoğlu

I am a second-year BSc Computer Science student at the University of Manchester (2025 to 2028 expected). My first-year average is 73.9% (First Class).

I work on the security of embedded systems, and on one question in particular: **which promises of the layer below can software rely on, and how do you prove it?**

## Selected projects

| Project | Question |
| --- | --- |
| [ct-cycles](https://github.com/can-yazicioglu/ct-cycles) ([try it](https://can-yazicioglu.github.io/ct-cycles/)) | When does a RISC-V core's mode for data-independent timing hide a branch on a secret, and when does it expose it? |
| [verified-image-swap](https://github.com/can-yazicioglu/verified-image-swap) ([try it](https://can-yazicioglu.github.io/verified-image-swap/)) | What must flash memory promise before a firmware swap can survive every power cut? Rust, with proofs in Verus. |
| [update-envelopes](https://github.com/can-yazicioglu/update-envelopes) ([try it](https://can-yazicioglu.github.io/update-envelopes/)) | Which combinations of faults brick a device during a firmware update? |
| [ota-rollback-model](https://github.com/can-yazicioglu/ota-rollback-model) | Does the ESP-IDF bootloader roll back as its design says? A formal model, compared with the unchanged C code. |
| [constant-time-mcu](https://github.com/can-yazicioglu/constant-time-mcu) | Where does clang turn constant-time C back into branches on microcontrollers? |
| [firmware-hardening-census-showcase](https://github.com/can-yazicioglu/firmware-hardening-census-showcase), [enclave-config-census](https://github.com/can-yazicioglu/enclave-config-census) | How do public firmware and enclave projects set their security options? |
| [lwip-fuzzing-showcase](https://github.com/can-yazicioglu/lwip-fuzzing-showcase) | How well does coverage-guided fuzzing reach an embedded TCP/IP stack? |

## Research

- **Cryptographic reverse firewalls**, since October 2026, with Dr Bernardo Magri and PhD student Mareta Ardyani at the University of Manchester. I lead the hardware feasibility study.
- **[Inventory before enforcement](https://github.com/can-yazicioglu/inventory-before-enforcement)**, with Prof. Dr. Murat Kayri at Van Yüzüncü Yıl University. When can a network allowlist be enforced for devices that cannot run security software? The ethics committee approved the field study in December 2026, and a passive recorder is now collecting data.
- **Under review:** two papers as sole author (IEEE Access, Computers & Security) and one with Prof. Kayri (International Journal of Information Security Science).

## Reports to other projects

- **MCUboot**, the bootloader for microcontrollers: [#3073](https://github.com/mcu-tools/mcuboot/issues/3073) with a [fix](https://github.com/mcu-tools/mcuboot/pull/3076), and [#3074](https://github.com/mcu-tools/mcuboot/issues/3074).
- **Zephyr**: a bug in its hardening tool, confirmed by the project and not treated as a security issue.

[Website](https://canyazicioglu.com) · [ORCID](https://orcid.org/0009-0002-5685-7479) · [Email](mailto:can.yazicioglu.w@gmail.com)
