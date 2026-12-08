# CMTAT analysis

Workspace gathering the [CMTA](https://github.com/CMTA) CMTAT ecosystem repositories as git submodules, grouped by topic.

## Clone

```bash
git clone --recurse-submodules <this-repo-url>
```

If the repository is already cloned without submodules:

```bash
git submodule update --init --recursive
```

`--recursive` also fetches each project's own dependencies (e.g. OpenZeppelin), which are needed to build or test them.

## Submodules

Versions are the commit each submodule is pinned to (`git describe --tags`). `vX.Y.Z+N` means N commits after tag `vX.Y.Z`.

### EVM

The two main CMTAT releases are:

- `EVM/CMTAT`: **v3.3.0**, the latest release;
- `EVM/CMTAT-v3.0.0`: **v3.0.0**, the latest audited release (Halborn).

Older releases are kept in `EVM/archive/` for reference only (see below).

| Path | Repository | Version |
| --- | --- | --- |
| `EVM/CMTAT` | [CMTA/CMTAT](https://github.com/CMTA/CMTAT) | v3.3.0 (latest) |
| `EVM/CMTAT-v3.0.0` | [CMTA/CMTAT](https://github.com/CMTA/CMTAT) | v3.0.0 (latest audited) |
| `EVM/RuleEngine` | [CMTA/RuleEngine](https://github.com/CMTA/RuleEngine) | v3.0.0-rc7 |
| `EVM/Rules` | [CMTA/Rules](https://github.com/CMTA/Rules) | v0.7.0 |
| `EVM/CMTAT-equivalency-assessment` | [CMTA/CMTAT-equivalency-assessment](https://github.com/CMTA/CMTAT-equivalency-assessment) | v0.3.0+7 |

### EVM standards

The official repository of the Ethereum ERCs, for the text of the standards CMTAT implements or is compared with (ERC-20, ERC-3643, ERC-5679, ERC-7201, ERC-7802, ERC-7943 and others). Each standard is one file, `ERCS/erc-<number>.md`. Some standards CMTAT cites are not in it: ERC-1643 exists only as a GitHub issue, and ERC-7551 has no file there. The repository has no tags: it is pinned to a commit and moves forward with `git pull`.

| Path | Repository | Version |
| --- | --- | --- |
| `EVM/standard/ERCs` | [ethereum/ERCs](https://github.com/ethereum/ERCs) | no tag (`f082e1c`) |

### EVM archive

Older CMTAT and RuleEngine releases, to compare with or trace the history of a behaviour. They are not the main releases: use `EVM/CMTAT` or `EVM/CMTAT-v3.0.0` instead.

| Path | Repository | Version |
| --- | --- | --- |
| `EVM/archive/CMTAT-v3.2.0` | [CMTA/CMTAT](https://github.com/CMTA/CMTAT) | v3.2.0 |
| `EVM/archive/CMTAT-v3.1.0` | [CMTA/CMTAT](https://github.com/CMTA/CMTAT) | v3.1.0 |
| `EVM/archive/CMTAT-v2.3.0` | [CMTA/CMTAT](https://github.com/CMTA/CMTAT) | v2.3.0 |
| `EVM/archive/CMTAT-v1.0` | [CMTA/CMTAT](https://github.com/CMTA/CMTAT) | 1.0 |
| `EVM/archive/RuleEngine-v2.0.5` | [CMTA/RuleEngine](https://github.com/CMTA/RuleEngine) | v2.0.5 |
| `EVM/archive/RuleEngine-v1.0.2.1` | [CMTA/RuleEngine](https://github.com/CMTA/RuleEngine) | v1.0.2.1 |

### CMTAT-EXTEND

| Path | Repository | Version |
| --- | --- | --- |
| `CMTAT-EXTEND/CMTAT-ACE` | [CMTA/CMTAT-ACE](https://github.com/CMTA/CMTAT-ACE) | v0.3.0 |
| `CMTAT-EXTEND/CMTAT-FIX` | [CMTA/CMTAT-FIX](https://github.com/CMTA/CMTAT-FIX) | v0.2.0+2 |

### EVM utility

| Path | Repository | Version |
| --- | --- | --- |
| `EVM/utility/CMTAT-Factory` | [CMTA/CMTAT-Factory](https://github.com/CMTA/CMTAT-Factory) | v0.5.0 |
| `EVM/utility/CMTAT-Foundry` | [CMTA/CMTAT-Foundry](https://github.com/CMTA/CMTAT-Foundry) | v0.3.0 |
| `EVM/utility/DebtEngine` | [CMTA/DebtEngine](https://github.com/CMTA/DebtEngine) | v0.3.0 |
| `EVM/utility/DocumentEngine` | [CMTA/DocumentEngine](https://github.com/CMTA/DocumentEngine) | v0.4.0 |
| `EVM/utility/IncomeVault` | [CMTA/IncomeVault](https://github.com/CMTA/IncomeVault) | v2.0.0-rc0 |
| `EVM/utility/SnapshotEngine` | [CMTA/SnapshotEngine](https://github.com/CMTA/SnapshotEngine) | v0.5.0 |

### EVM cross-chain bridges

| Path | Repository | Version |
| --- | --- | --- |
| `EVM/cross-chain-bridge/CMTAT-CCIP` | [CMTA/CMTAT-CCIP](https://github.com/CMTA/CMTAT-CCIP) | no tag (`c4f946d`) |
| `EVM/cross-chain-bridge/CMTAT-LayerZero` | [CMTA/CMTAT-LayerZero](https://github.com/CMTA/CMTAT-LayerZero) | v0.2.0+1 |

### Confidentiality

| Path | Repository | Version |
| --- | --- | --- |
| `confidentiality/CMTAT-Confidential` | [CMTA/CMTAT-Confidential](https://github.com/CMTA/CMTAT-Confidential) | v1.0.0 |
| `confidentiality/private-CMTAT-aztec` | [CMTA/private-CMTAT-aztec](https://github.com/CMTA/private-CMTAT-aztec) | v0.5.0+3 |
| `confidentiality/CMTAT-Canton` | [CMTA/CMTAT-Canton](https://github.com/CMTA/CMTAT-Canton) | v0.1.0 |

### Other blockchains

| Path | Repository | Version |
| --- | --- | --- |
| `blockchain/CMTAT-Cardano` | [CMTA/CMTAT-Cardano](https://github.com/CMTA/CMTAT-Cardano) | v0.2.0 |
| `blockchain/CMTAT-Solana` | [CMTA/CMTAT-Solana](https://github.com/CMTA/CMTAT-Solana) | v1.0.0 |
| `blockchain/CMTAT-Tezos-FA2` | [CMTA/CMTAT-Tezos-FA2](https://github.com/CMTA/CMTAT-Tezos-FA2) | v1.0+1 |
| `blockchain/cpt-rwa-ch-cmta-reference` | [CMTA/cpt-rwa-ch-cmta-reference](https://github.com/CMTA/cpt-rwa-ch-cmta-reference) | no tag (`aec81d6`) |
| `blockchain/standard/CIPs` | [cardano-foundation/CIPs](https://github.com/cardano-foundation/CIPs) | no tag (`86167ea`) |
| `blockchain/standard/solana-improvement-documents` | [solana-foundation/solana-improvement-documents](https://github.com/solana-foundation/solana-improvement-documents) | no tag (`1974773`) |
| `blockchain/standard/solana-token-2022` | [solana-program/token-2022](https://github.com/solana-program/token-2022) | program@v12.0.0 |

`blockchain/cpt-rwa-ch-cmta-reference` is the Cardano contract set (Aiken, Plutus V3, built on CIP-113) recognised by the CMTA Expert Committee on 6 October 2026 as a Recognized Smart Contract for tokenized shares. The recognised commit is `36cc71b`, release 1.0.0. The pinned commit `aec81d6` only adds documentation after it: the README and the signed decision in `documents/certification/`. The scripts are the same, and `plutus.json` has the recognised SHA-256 `3ecc7061…f8c48e`.

`blockchain/CMTAT-Solana` is a specification, not a program: the guidelines to deploy a CMTAT-compliant token on Solana with the existing token programs, in its README and in `CMTAT_Solana_SpecificationV1.0.0.pdf`.

`blockchain/standard/CIPs` is the official repository of the Cardano Improvement Proposals, the Cardano counterpart of the ERCs. Each proposal is a folder, `CIP-<number>/README.md`. The ones the Cardano CMTA contracts rely on are CIP-113, programmable tokens (status Proposed), CIP-68, the metadata token that carries the name, ticker and decimals, and CIP-57, the Plutus blueprint format of `plutus.json`. The repository has no tags: it is pinned to a commit.

`blockchain/standard/solana-improvement-documents` holds the Solana Improvement Documents (SIMDs), one file per proposal in `proposals/`. Unlike the ERCs and CIPs, they cover the protocol: validator, runtime and fees. The token programs CMTAT-Solana relies on, SPL Token and Token-2022 with its extensions, are specified in their own repositories, not as SIMDs. The one token-related proposal is SIMD-0266, an efficient token program. The repository has no tags: it is pinned to a commit.

`blockchain/standard/solana-token-2022` is the Token-2022 program, also called Token Extensions: the token program with the extensions CMTAT-Solana builds on, such as the permanent delegate, the default account state and the transfer hook. On Solana, the program's code is the token specification. The repository tags each component separately; the pin is the latest release of the on-chain program, `program@v12.0.0` (2026-10-28), and the clients, CLI and confidential-transfer crates in the same repository are at the versions of that commit.

## CMTA standard documents

The CMTA standard PDFs are available in [`EVM/CMTAT-equivalency-assessment/doc/`](EVM/CMTAT-equivalency-assessment/doc/):

- `cmtat-framework-functional-specifications-june-2026.pdf`: CMTAT framework functional specifications (June 2026)
- `cmta-standard-for-the-tokenization-of-debt-instruments-using-distributed-ledger-technology-may-2025.pdf`: CMTA standard for the tokenization of debt instruments (May 2025)

Other CMTA standards are in [`cmta_document/`](cmta_document/):

| File | Document | Version |
| --- | --- | --- |
| [`cmta-standard-for-the-tokenization-of-equity-securities-en.pdf`](cmta_document/cmta-standard-for-the-tokenization-of-equity-securities-en.pdf) | Standard for the tokenization of shares of Swiss corporations using DLT | September 12, 2024 (adopted December 2021, modified October 2022) |
| [`cmta-digital-assets-custody-standard-dacs-en-approved-1st-may-2025.pdf`](cmta_document/cmta-digital-assets-custody-standard-dacs-en-approved-1st-may-2025.pdf) | Digital Assets Custody Standard (DACS) | May 2025 (adopted October 2020, updated March 2023) |
| [`cmta-digital-assets-aml-standards-for-issuers-final-10-september-2024.pdf`](cmta_document/cmta-digital-assets-aml-standards-for-issuers-final-10-september-2024.pdf) | Digital Assets AML Standards for Issuers | September 2024 |
| [`cmta-digital-assets-aml-standards-for-financial-intermediaries-10-september-2024.pdf`](cmta_document/cmta-digital-assets-aml-standards-for-financial-intermediaries-10-september-2024.pdf) | Digital Assets AML Standards for Financial Intermediaries | September 2024 |

## Updating a submodule

```bash
cd EVM/Rules
git fetch --tags
git checkout <tag>
cd -
git add EVM/Rules
git commit -m "Bump Rules to <tag>"
```

Update the version in the table above at the same time. Check the current pins with `git submodule status`.

## Local files

`draft/` (questions, answers, feedback and archived notes) is listed in `.gitignore` and is not committed.
