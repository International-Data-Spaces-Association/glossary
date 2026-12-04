# IDSA Glossary

The IDSA Glossary is the shared terminology of the International Data Spaces Association (IDSA). It defines the terms used across IDSA documents, so that the same word means the same thing wherever it appears.

Current version: **2026-4** (see [Versions](#versions))

## Read the glossary

- Rendered version in the [IDSA Knowledge Base](https://kb.internationaldataspaces.org/external/glossary/glossary/)
- Source in this repository: [docs/glossary.md](docs/glossary.md)

## How the glossary is used in IDSA documents

The glossary is published as part of the [IDSA Knowledge Base](https://kb.internationaldataspaces.org/), together with the Manifesto of International Data Spaces, the IDSA Rulebook and the IDS Reference Architecture Model (IDS-RAM). The Knowledge Base takes the content of the `docs/` folder of this repository.

The IDS-RAM refers to this glossary for its terminology. The aim is that all IDSA documents, including the IDSA Rulebook, use the terms as defined here and link to the glossary instead of defining terms again.

## Principles

The glossary is maintained by the IDSA working groups. It follows these principles:

1. **Reuse before defining.** Where a standard or specification already defines a term, the glossary quotes that definition word for word and names the source with its version and clause. The main sources are:
   - ISO/IEC 20151-1 Dataspace concepts and characteristics
   - Dataspace Protocol (DSP), ISO/IEC 26450
   - Decentralized Claims Protocol (DCP), ISO/IEC 26451
2. **Explain every deviation.** Where IDSA uses a term differently from a source, the entry keeps the source definition and adds an "IDSA note" that explains where and why IDSA deviates. For example, ISO/IEC 20151-1 prefers "dataspace", while IDSA writes "data space".
3. **Define only what is missing.** IDSA writes its own definition only where no suitable definition exists in a standard or specification. Such definitions come from the IDSA Rulebook or the IDS-RAM and name that document as the source.
4. **Link related terms.** Where sources define related concepts with different terms, for example "Participant" in the DSP and "dataspace participant" in ISO/IEC 20151-1, the entries refer to each other.

## Structure of an entry

Every entry follows the same template:

```markdown
### term

Admitted alternative term: alternative (only if the source gives one)

definition, quoted from the source

Note 1 to entry: notes from the source, one paragraph each

IDSA note: where and why IDSA deviates (only if needed)

See also: [related term](#related-term)

(Source: [document and version](link), clause)
```

Terms from ISO/IEC 20151-1 are written in lower case, following ISO practice. Terms from the DSP and the DCP are capitalized, following those specifications.

## Versions

The glossary is released together with the other IDSA documents in the Knowledge Base. Releases are named by year and number, for example 2026-4. Details are listed in the [changelog](CHANGELOG.md).

| Version | Status | Main changes |
| --- | --- | --- |
| 2026-4 | Current | Aligned with ISO/IEC 20151-1, DSP 2025-1-err2 and DCP 1.0.1. One entry template, corrected sources, new terms from ISO/IEC 20151-1 and the DCP. |
| 2026-1 | Release candidate | First version, based on ISO/IEC DIS 20151 and DSP 2025-1. |

## Contribute

Proposals for new terms or changes are discussed in the [issues](../../issues) of this repository. Changes are made through pull requests, which are reviewed by the working groups before they are merged. Every pull request runs a Markdown lint and a link check.

To take part in the working groups, become a member of the IDSA and join a [working group](https://internationaldataspaces.org/we/working-groups/).

Please also see the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

The glossary is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](LICENSE.md).
