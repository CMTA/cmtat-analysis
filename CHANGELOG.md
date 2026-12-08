# Changelog

This repository holds no code of its own. It gathers the CMTA repositories as git submodules, and CMTA standard documents, to analyse the CMTAT ecosystem. A version records what the workspace contains: which repositories, pinned at which release or commit, and which documents.

## Versioning

Versions are `MAJOR.MINOR`.

- **MAJOR**: there is no criterion for a major version for the moment, so versions stay at `0.x`. The criterion will be defined here when one is needed.
- **MINOR**: every change: a repository or document is added or removed, a submodule is moved to another release or commit, a folder is renamed or moved, the README is corrected.
  - A change that breaks paths, such as a folder renamed or moved or a submodule removed, is marked `Breaking` in its entry, because links, notes and scripts that point into the workspace must then be updated.

## Change types

- `Added`: a new submodule or document.
- `Changed`: a submodule moved to another pin, written `old → new`; a folder renamed or moved.
- `Removed`: a submodule or document taken out.
- `Documentation`: changes to the README or to this file only.
- `Breaking`: a mark added to an entry of any type when it breaks paths into the workspace.

Each entry names the path, the repository and the pin, as in the README tables.

## Checklist before a new version

- Every pin in the README tables matches `git submodule status`, in the `git describe --tags` form: `vX.Y.Z+N` means N commits after a tag, and a repository without tags is pinned by its short commit hash.
- Every submodule in `.gitmodules` has a row in the README, in the right group, and every row has a submodule.
- Every link in the README resolves to a file or folder that exists.
- `git submodule update --init --recursive` succeeds on a fresh clone.
- Nothing under `draft/` is committed.
- Tag the commit with the version: `git tag v<version>`.

## Unreleased

## [0.1] - 2026-12-08

### Summary

First recorded version. The workspace holds 32 submodules: the CMTA repositories in five groups, an archive of older CMTAT and RuleEngine releases, and the standards repositories of Ethereum, Cardano and Solana. It also holds six CMTA standard documents. The two main CMTAT releases are v3.3.0, the latest, and v3.0.0, the latest audited one.

### Added

EVM:

- `EVM/CMTAT`: CMTA/CMTAT v3.3.0, the latest release.
- `EVM/CMTAT-v3.0.0`: CMTA/CMTAT v3.0.0, the latest audited release (Halborn).
- `EVM/RuleEngine`: CMTA/RuleEngine v3.0.0-rc7.
- `EVM/Rules`: CMTA/Rules v0.7.0.
- `EVM/CMTAT-equivalency-assessment`: CMTA/CMTAT-equivalency-assessment v0.3.0+7.

EVM archive, older releases kept for comparison only:

- `EVM/archive/CMTAT-v3.2.0`, `EVM/archive/CMTAT-v3.1.0`, `EVM/archive/CMTAT-v2.3.0`, `EVM/archive/CMTAT-v1.0`: CMTA/CMTAT v3.2.0, v3.1.0, v2.3.0 and 1.0.
- `EVM/archive/RuleEngine-v2.0.5`, `EVM/archive/RuleEngine-v1.0.2.1`: CMTA/RuleEngine v2.0.5 and v1.0.2.1.

CMTAT-EXTEND:

- `CMTAT-EXTEND/CMTAT-ACE`: CMTA/CMTAT-ACE v0.3.0.
- `CMTAT-EXTEND/CMTAT-FIX`: CMTA/CMTAT-FIX v0.2.0+2.

EVM utility:

- `EVM/utility/CMTAT-Factory`: CMTA/CMTAT-Factory v0.5.0.
- `EVM/utility/CMTAT-Foundry`: CMTA/CMTAT-Foundry v0.3.0.
- `EVM/utility/DebtEngine`: CMTA/DebtEngine v0.3.0.
- `EVM/utility/DocumentEngine`: CMTA/DocumentEngine v0.4.0.
- `EVM/utility/IncomeVault`: CMTA/IncomeVault v2.0.0-rc0.
- `EVM/utility/SnapshotEngine`: CMTA/SnapshotEngine v0.5.0.

EVM cross-chain bridges:

- `EVM/cross-chain-bridge/CMTAT-CCIP`: CMTA/CMTAT-CCIP, no tag, commit `c4f946d`.
- `EVM/cross-chain-bridge/CMTAT-LayerZero`: CMTA/CMTAT-LayerZero v0.2.0+1.

Confidentiality:

- `confidentiality/CMTAT-Confidential`: CMTA/CMTAT-Confidential v1.0.0.
- `confidentiality/private-CMTAT-aztec`: CMTA/private-CMTAT-aztec v0.5.0+3.
- `confidentiality/CMTAT-Canton`: CMTA/CMTAT-Canton v0.1.0.

Other blockchains:

- `blockchain/CMTAT-Cardano`: CMTA/CMTAT-Cardano v0.2.0.
- `blockchain/CMTAT-Solana`: CMTA/CMTAT-Solana v1.0.0, the CMTAT specification for Solana, with its PDF; it contains no program code.
- `blockchain/CMTAT-Tezos-FA2`: CMTA/CMTAT-Tezos-FA2 v1.0+1.
- `blockchain/cpt-rwa-ch-cmta-reference`: CMTA/cpt-rwa-ch-cmta-reference, no tag, commit `aec81d6`.
  - The Cardano contract set recognised by the CMTA Expert Committee on 6 October 2026 as a Recognized Smart Contract for tokenized shares.
  - The recognised commit is `36cc71b`, release 1.0.0. The pinned commit adds only documentation after it, and its `plutus.json` has the recognised SHA-256.

Standards of the target blockchains, the text the CMTA implementations are checked against:

- `EVM/standard/ERCs`: ethereum/ERCs, no tag, commit `f082e1c`. The official repository of the Ethereum ERCs, in its own group "EVM standards".
- `blockchain/standard/CIPs`: cardano-foundation/CIPs, no tag, commit `86167ea`. The Cardano Improvement Proposals, among them CIP-113 and CIP-68, which the Cardano contracts rely on.
- `blockchain/standard/solana-improvement-documents`: solana-foundation/solana-improvement-documents, no tag, commit `1974773`. The Solana Improvement Documents, which cover the protocol rather than the token programs.
- `blockchain/standard/solana-token-2022`: solana-program/token-2022, pinned to the program release `program@v12.0.0`. The Token-2022 program, whose extensions CMTAT-Solana builds on.

Documents, in `cmta_document/`:

- Standard for the tokenization of shares of Swiss corporations using DLT, version of September 12, 2024.
- Digital Assets Custody Standard (DACS), May 2025.
- Digital Assets AML Standards for Issuers, September 2024.
- Digital Assets AML Standards for Financial Intermediaries, September 2024.

Two more standards come with `EVM/CMTAT-equivalency-assessment`, in its `doc/` folder: the CMTAT framework functional specifications of June 2026, and the standard for the tokenization of debt instruments of May 2025.

### Documentation

- README: how to clone with the submodules, one table per group with the pinned versions, the list of CMTA standard documents, and how to update a submodule.
- `draft/` holds local questions, answers and notes, and is listed in `.gitignore`.
