# tinySDLS

An open-source, driver-agnostic C99 library that implements the CCSDS 355.0-B-2 (Space Data Link Security) standard for small satellites based on microcontrollers (e.g., ARM Cortex-M). It is designed to help academic and amateur teams easily incorporate authentication and encryption for telecommand (TC) and telemetry (TM) frames, without the need for dynamic memory allocation or an operating system.

## Status

Project in the planning phase.

## Planned scope

- C99 core (without `malloc`) featuring AES-GCM and persistent IV counters stored in Flash
- Adapters for EmbeddedSDLP and OSDLP
- CLI-based verifier for ground stations
- Fuzzing, interoperability testing (using CryptoLib and Yamcs), and a demonstration on an STM32 Nucleo board
