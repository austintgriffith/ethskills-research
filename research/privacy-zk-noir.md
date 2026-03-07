# Privacy on Ethereum: ZK, Noir, and the CROPS Gap

## Status
**Research stage** — not yet a skill. Needs baseline testing and verification before promotion to ethskills.com.

## Why This Matters

Vitalik introduced CROPS (Censorship Resistance, Open Source, Privacy, Security) as the non-negotiable properties of Ethereum (March 2026, building on Aya Miyaguchi's 2025 EF framing). Privacy is the one where Ethereum's current application stack fails hardest.

**The problem:** Ethereum's default is total transparency. Every transaction, every balance, every interaction is public and permanent. Connect an ENS name to an address and your entire financial history is exposed. This isn't a bug — it's how the EVM works. But it's a CROPS failure, and Vitalik explicitly called it out: "the entire stack so far has not been built around privacy. Great, let's build a radically different Ethereum application stack."

## What LLMs Get Wrong

### "Just hash it"
LLMs will suggest `keccak256(secret)` to "hide" data onchain. The hash hides the input, but the commitment is still linked to the caller's address. You've hidden what, but not who.

### "Just encrypt it"
Encryption onchain creates a key management problem. Who holds the decryption key? If it's onchain, it's not private. If it's offchain, data availability breaks. LLMs don't think through this tradeoff.

### "Use a mixer"
Post-Tornado Cash sanctions, LLMs either refuse to discuss mixing or suggest it without understanding the legal landscape. The answer in 2026 is **Privacy Pools** (compliance-compatible privacy), not mixers.

### Commit-reveal is private
LLMs know commit-reveal but don't flag that the reveal still comes from the same address. The pattern hides *timing*, not *identity*.

### Voting = just use Snapshot
LLMs default to Snapshot (offchain, identity-linked voting) without recognizing that public votes enable coercion and retaliation. Private voting requires ZK proofs.

## The Core Pattern: Commitments + Nullifiers

This is the atomic unit of onchain privacy. Everything else builds on it.

1. **Commit** from address A — publish `hash(secret)` to a Merkle tree
2. **Prove membership** — generate a ZK proof that you know a secret whose hash is in the tree, without revealing which leaf
3. **Act** from address B — submit the proof + a **nullifier** (derived from the secret) that prevents double-spending
4. The nullifier ensures one-person-one-action without linking address B back to address A

**The link between A and B is broken.** This is what makes it privacy, not just obscurity.

**Reference implementation:** SpeedRunEthereum ZK Voting Challenge — https://speedrunethereum.com/challenge/zk-voting
- Uses Noir for the ZK circuit
- Scaffold-ETH 2 for the full stack
- Teaches: LeanIMT (incremental Merkle tree), commitments, nullifiers, proof generation, Solidity verifier
- This is the best hands-on introduction to the commitment-nullifier pattern

## The Tool: Noir

**Noir** (https://noir-lang.org) is the high-level language for writing ZK circuits. It's to privacy what Solidity is to smart contracts.

- Created by Aztec
- Compiles to ACIR (Abstract Circuit Intermediate Representation)
- **Barretenberg** (`bb`) is the default proving backend — generates proofs and Solidity verifier contracts
- Toolchain: `noirup` to install, `nargo` to compile/execute/test
- Inputs are **private by default**, use `pub` keyword for public inputs
- Can generate a `Verifier.sol` contract that any Ethereum contract can call

**What an LLM needs to know:** Noir exists, it's the dominant ZK circuit language in the Ethereum ecosystem (2026), and it replaces the need to write raw Circom/R1CS. The SpeedRunEthereum ZK voting challenge uses it end-to-end.

**Docs:** https://noir-lang.org/docs/getting_started/quick_start

## Production Privacy Tools (March 2026)

### 0xbow Privacy Pools
- **Status:** Live on Ethereum mainnet since March 2025
- **Volume:** ~$6M processed, 1,500+ users, 1,186+ withdrawals
- **Supports:** ETH, WBTC, USDC, USDT, DAI
- **Key innovation:** Privacy WITH compliance — users prove their funds don't come from sanctioned sources using **association sets**, without revealing full transaction history
- **Why it matters:** Tornado Cash got sanctioned because it mixed clean and dirty funds indistinguishably. Privacy Pools solve this by letting users prove "I'm NOT in the bad set" via ZK proofs
- **Funding:** $3.5M seed (Nov 2025), EF-backed
- **Based on:** Vitalik Buterin / Jacob Illum / Ameen Soleimani research paper
- **Website:** https://0xbow.io

### Railgun
- **Status:** Live on Ethereum, Arbitrum, Polygon, Base
- **TVL:** ~$70M through 2025, $2B+ processed
- **What it does:** Shielded DeFi — deposit tokens into a shielded pool, interact with DeFi protocols privately, unshield when needed
- **Pattern:** "Shield once, trade privately forever, unshield only when needed"
- **Uses ZK proofs** for every shielded interaction (swaps, transfers, DeFi)
- **Railway Wallet** is the primary interface

### Stealth Addresses (ERC-5564)
- **Status:** Coming to Ethereum — active integration push (Feb 2026)
- **What it does:** Generate a one-time address for each incoming transaction. Receiver can spend without linking back to their public identity.
- **How:** Sender uses receiver's public meta-address to derive a unique stealth address. Only the receiver can compute the private key for that address.
- **ERC-5564** defines the stealth address standard; **ERC-6538** defines the registry for stealth meta-addresses

### Aztec
- **Status:** Privacy-first ZK L2, building toward mainnet
- **What it does:** Private smart contracts by default — different execution model from standard EVM
- **Noir** originated here
- **Not just a tool** — it's a full L2 with a private execution environment

## Protocol-Level Privacy (Coming)

### Glamsterdam Upgrade (Expected H1 2026)
- **ePBS** (enshrined Proposer-Builder Separation) — protocol-level separation of block building
- **FOCIL** (Fork-Choice enforced Inclusion Lists) — censorship resistance for transaction inclusion
- **"Big FOCIL"** — Vitalik's proposal to expand inclusion list scope
- **Encrypted mempools** — transactions hidden until included in a block, preventing frontrunning/sandwich attacks (MEV protection = privacy at the transaction layer)

### What this means for builders
Protocol-level privacy (encrypted mempools, FOCIL) protects the *transaction submission* layer. Application-level privacy (Noir circuits, Privacy Pools, Railgun, stealth addresses) protects the *data* layer. Both are needed. An app with perfect ZK proofs still leaks information if the mempool reveals what you're doing before inclusion.

## The CROPS Privacy Lens

When evaluating any Ethereum application for privacy:

1. **What can an observer learn?** Watch the chain — what's visible? Addresses, amounts, timing, interaction patterns?
2. **What can an RPC provider learn?** The frontend sends transactions through an RPC. The provider sees IP addresses, transaction contents before submission. Are you using a private RPC?
3. **What can a block builder learn?** Pre-inclusion, the builder sees your transaction. Can they frontrun or extract value? (Encrypted mempools fix this at the protocol level.)
4. **What links are permanent?** ENS → address → full history. Token approvals reveal relationships. Event logs are indexed forever.
5. **Is the privacy compliance-compatible?** Can users prove they're not associated with sanctioned funds? (Privacy Pools pattern vs. mixer pattern)

## Tensions With Other CROPS Properties

- **Privacy vs. Open Source** — How do you make a system verifiable if the data is hidden? Answer: ZK proofs (verify correctness without seeing data). But an LLM won't default to this architecture.
- **Privacy vs. Censorship Resistance** — Sanctioned privacy tools get their frontends taken down, killing CR at the app layer. Compliance-compatible privacy (0xbow model) navigates this.
- **Privacy vs. Security** — Privacy can hide exploits. If balances are shielded, how do you detect a drain in real time? Monitoring becomes harder.

## What Needs Verification Before This Becomes a Skill

- [ ] Baseline test: ask stock LLMs to "build a private voting app on Ethereum" — what do they produce without guidance?
- [ ] Baseline test: ask "how would you add privacy to a token transfer dApp?" — do they suggest Noir/Privacy Pools or just "encrypt it"?
- [ ] Verify 0xbow contract addresses and current TVL
- [ ] Verify ERC-5564 implementation status — is it actually deployed or still ERC stage?
- [ ] Test the SpeedRunEthereum ZK voting challenge end-to-end to confirm Noir/nargo/bb versions are current
- [ ] Check if Aztec has a mainnet date or is still testnet-only
- [ ] Research: what does a "privacy-first Scaffold-ETH 2 template" look like? Could we build one?

## Key Sources
- Vitalik CROPS tweet: https://x.com/VitalikButerin/status/2029662920318275935
- SpeedRunEthereum ZK Voting: https://speedrunethereum.com/challenge/zk-voting
- Noir docs: https://noir-lang.org/docs/getting_started/quick_start
- 0xbow Privacy Pools: https://0xbow.io
- Privacy Pools paper: Buterin, Illum, Soleimani et al.
- Railgun: https://railgun.org
- ERC-5564 (Stealth Addresses): https://eips.ethereum.org/EIPS/eip-5564
- Glamsterdam / FOCIL / encrypted mempools: Vitalik blog post (Mar 2026)
