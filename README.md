# TVS — Trustless Voting System

A cryptographic voting system that achieves voter privacy, vote integrity, and public verifiability — without requiring trust in any single authority.

## The Problem

Every electronic voting system in use today requires voters to trust someone: an administrator, a vendor, a government agency. TVS eliminates that requirement. The system is designed so that no single party — not the server, not the database operator, not any individual trustee — can determine how any voter voted, alter any ballot, or produce fraudulent results.

## How It Works

TVS combines six cryptographic primitives into a unified protocol:

| Layer | Function | Primitive |
|-------|----------|-----------|
| **Credential Issuance** | Voter receives a signed credential that cannot be traced back to their identity | Chaum blind signatures (RSA-2048) |
| **Vote Encryption** | Ballot is encrypted in the voter's browser before transmission | AES-256-GCM + RSA-OAEP hybrid encryption |
| **Immutable Ledger** | Encrypted votes are stored in a tamper-evident append-only structure | SHA-256 Merkle tree |
| **Validity Proofs** | Vote validity is proven without revealing vote content | Groth16 zk-SNARKs |
| **Key Distribution** | The election private key is split among multiple trustees — it never exists in one place | Shamir Secret Sharing + Feldman VSS + Shoup threshold RSA |
| **External Anchoring** | Election commitment is anchored to an immutable public ledger | Bitcoin OP_RETURN (~$0.50 per election) |

The database never sees a plaintext vote. The private key never exists in a single location. Voters verify their own ballots. Anyone can audit the results.

## Benchmark Results

**1,000,000 voters — multi-jurisdiction stress test**

- 5 ballot questions across federal, state, and county jurisdictions
- 5,000,000 total encrypted ballots processed
- 50 concurrent connections
- **Completed in ~3 minutes 33 seconds (4,682 votes/sec sustained)**
- Zero failures. Zero data corruption.
- Run on a single Apple M1 MacBook.

Full benchmark log: [`stress-test-1M-voters`](./stress-test-1M-voters)

## Whitepaper

The complete technical specification — covering the cryptographic protocol, data flow, security model, adversary analysis, and scaling architecture:

[`The_Whitepaper`](./The_Whitepaper)

## No Novel Cryptography

TVS does not claim any new cryptographic primitives. Every component is built on peer-reviewed, battle-tested research:

- Chaum (1982) — Blind Signatures
- Shamir (1979) — Secret Sharing
- Feldman (1987) — Verifiable Secret Sharing
- Shoup (2000) — Threshold RSA
- Groth (2016) — zk-SNARKs
- Merkle (1987) — Hash Trees
- Nakamoto (2008) — Proof-of-Work Timestamping

The contribution is orchestration — combining these primitives into a system that is trustless, verifiable, and performant at national scale.

## Implementation

A working implementation exists. It is not included in this repository.

Inquiries: jasonsutter87@gmail.com

## License

This whitepaper and its associated benchmark data are published under [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/). You may share this work with attribution. You may not distribute modified versions.

&copy; 2025 Jason Sutter. All rights reserved.
