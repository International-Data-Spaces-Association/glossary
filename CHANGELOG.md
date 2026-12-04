<!-- markdownlint-configure-file { "MD024": { "siblings_only": true } } -->

# Changelog

All notable changes to the IDSA Glossary are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/). Releases are named by year and number, for example 2026-4.

## [2026-4] - YYYY-MM-DD

### Added

- Terms from ISO/IEC 20151-1: environment, trust anchor and assurance
- Terms from the Decentralized Claims Protocol (DCP) 1.0.1: DID, Holder, Issuer, Subject, Verifiable Credential, Verifiable Data Registry, Verifiable Presentation and Verifier (#12)
- Placeholders for access policy and usage policy, with definitions to follow (#9)
- Note 1 to entry for Agreement from the Dataspace Protocol (DSP) 2025-1-err2
- Explanation of where and why IDSA deviates from a source, starting with "data space"
- README with purpose, principles, entry template and version information, and this changelog

### Changed

- Sources aligned with ISO/IEC 20151-1 with clause numbers, DSP 2025-1-err2 (ISO/IEC 26450) and DCP 1.0.1 (ISO/IEC 26451), each linked (#10)
- Definitions of data space and trust updated to ISO/IEC 20151-1
- One template for all entries, with each note in its own paragraph (#8)
- Entries in section D sorted alphabetically
- Pull request checks defined in this repository: Markdown lint and link check (#15)

### Fixed

- Missing source for Provider and wrong source for Agreement
- Leftover footnote markers from the ISO text that rendered as broken links (#6)

### Removed

- Message, which the DSP no longer defines
- trustworthiness, which ISO/IEC 20151-1 no longer defines
- Release workflow for PDF export, which the glossary does not need

## [2026-1] - Release candidate

### Added

- First version of the glossary, based on ISO/IEC DIS 20151 and the DSP 2025-1
