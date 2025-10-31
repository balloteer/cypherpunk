# Balloteer @ Colosseum Cypherpunk

Balloteer is a real-world voting platform - bringing cost-efficient, scalable governance to Telegram communities, DAOs, enterprises and citizens.

For the hackathon, we are submitting 3 repos:

**mpl-gov-micro** is a simplified governance program built natively with zkCompression for maximum scalability and minimum costs. Unlike traditional DAO tooling (SPL Governance), we focus solely on voting mechanics with strategic use of Light Protocol's zkCompression to achieve **100x cost reduction** while maintaining real-time performance. Core Features:

- ✅ **Lightweight Elections**: Create elections in seconds
- ✅ **zkCompression Native**: Strategic use for 100x cost savings
- ✅ **Batch Voting**: Up to 50 votes per transaction
- ✅ **Flexible Voting Types**: Daily polls, governance votes, enterprise decisions
- ✅ **Attestation-Gated**: Integrates with ballo-sns for sybil resistance
- ✅ **Real-time Results**: No indexer latency on vote counts
- ✅ **Audit Trail**: Compressed historical records


**solana-private-votes** is a layer for Solana governance votes using **ElGamal encryption**, **Zero-Knowledge proofs**, and **Multi-Party Computation (MPC)** via the Arcium network. This project implements a privacy-preserving voting system for Solana that ensures:

- ✅ **Vote Privacy**: Individual votes remain encrypted using ElGamal encryption
- ✅ **Verifiable Results**: Results are publicly verifiable without revealing individual choices
- ✅ **Double-Vote Prevention**: Nullifier-based system prevents voters from voting twice
- ✅ **Eligibility Verification**: Zero-knowledge proofs ensure only registered voters can vote
- ✅ **Distributed Trust**: No single party can decrypt individual votes (MPC-based)

**balloteer-app** is a simplistic example of client-serving application built on top of our protocol. It is built using Grammy and Postgres for persistance.

## License

MIT

## Credits

- Vicenzo Tulio
- RenaTo MaFra