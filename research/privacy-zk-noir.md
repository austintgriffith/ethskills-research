# Privacy on Ethereum: Research Notes

## Status
**Early research** — needs baseline testing before any of this becomes a skill.

## The Problem

Ethereum's default stack is fully transparent. Every transaction, balance, and interaction is public and permanent. ENS name → address → complete financial history. This is a known gap in the CROPS framework (Censorship Resistance, Open Source, Privacy, Security) that Aya Miyaguchi introduced in 2025 and Vitalik amplified in March 2026.

Vitalik's framing: "the entire stack so far has not been built around privacy."

## The Short Version

Privacy on Ethereum is hard. It's coming at the application layer. The key tool is **Noir** — a language for writing zero-knowledge circuits that compiles down to proofs a Solidity contract can verify.

## What to Study

### The Core Pattern: Commitments + Nullifiers
The fundamental privacy primitive onchain. Commit from address A, prove membership via ZK proof, act from address B with a nullifier that prevents double-spending. The link between A and B is broken.

**Hands-on reference:** SpeedRunEthereum ZK Voting Challenge
https://speedrunethereum.com/challenge/zk-voting
- Uses Noir + Scaffold-ETH 2
- Teaches: Merkle trees, commitments, nullifiers, proof generation, Solidity verifier contracts
- Full commit → prove → vote flow where votes are unlinkable to voter identity

### Noir
https://noir-lang.org
- High-level language for ZK circuits, created by Aztec
- Compiles to ACIR, uses Barretenberg (`bb`) as proving backend
- Can generate `Verifier.sol` contracts deployable on Ethereum
- Inputs are private by default, `pub` keyword for public inputs
- Toolchain: `noirup` to install, `nargo` to compile/execute/test

### Production Tools to Investigate
- **0xbow Privacy Pools** (https://0xbow.io) — compliance-compatible privacy, live on mainnet since March 2025. Based on Vitalik/Illum/Soleimani research. Needs onchain verification of claims.
- **Railgun** (https://railgun.org) — shielded DeFi on Ethereum/Arbitrum/Polygon/Base. Needs onchain verification.
- **Stealth Addresses (ERC-5564 / ERC-6538)** — one-time receiving addresses. Unclear what's actually deployed vs. still in spec. Needs verification.
- **Aztec** — privacy-first ZK L2, Noir originated here. Mainnet status unclear.

## Open Questions

- [ ] **Baseline test needed:** Ask stock LLMs to build a private voting app or add privacy to a token transfer. What do they actually produce? Do they reach for Noir or just say "hash it"?
- [ ] **Is Noir actually dominant?** Circom, Halo2, SP1, RISC Zero zkVMs all exist. What's the real landscape?
- [ ] **0xbow / Railgun claims** — press release numbers, not verified onchain. Need `cast` verification.
- [ ] **ERC-5564** — is this deployed and usable, or still just an ERC on paper?
- [ ] **Glamsterdam** — encrypted mempools and FOCIL are being discussed but may be speculative. Don't write as confirmed.
- [ ] **What does a "privacy-first SE2 template" look like?** Could we build one beyond the ZK voting challenge?
- [ ] **Where does this live in ethskills?** Standalone `privacy/SKILL.md`? Section in `concepts/`? Tied to CROPS?

## Key Sources
- Aya Miyaguchi CROPS framework (2025 EF "Infinite Garden" vision)
- Vitalik tweet (Mar 5, 2026): https://x.com/VitalikButerin/status/2029662920318275935
- SpeedRunEthereum ZK Voting: https://speedrunethereum.com/challenge/zk-voting
- Noir docs: https://noir-lang.org/docs/getting_started/quick_start
- Privacy Pools paper: Buterin, Illum, Soleimani et al.
