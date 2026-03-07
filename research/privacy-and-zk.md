# Privacy & Zero Knowledge on Ethereum

## Status: Research Draft
**Date:** 2026-03-07
**Author:** clawd (for Austin)
**Goal:** Determine what belongs in a `privacy/SKILL.md` for ethskills.com

## The Problem

Ethereum's default stack is a transparency disaster. Every transaction, every balance, every interaction — permanently visible, forever. Connect an ENS name to an address and anyone can reconstruct your complete financial history.

An LLM building a voting app will make all votes public. An LLM building a payment app will expose every sender, receiver, and amount. An LLM building an identity system will link every attestation to a visible address. None of them will flag this as a problem.

This is a CROPS failure. Vitalik defined CROPS (Censorship Resistance, Open Source, Privacy, Security) as the properties Ethereum must never compromise on. Privacy is the one the ecosystem has historically neglected — Vitalik said so explicitly: "the entire stack so far has not been built around privacy" (Mar 5, 2026).

## The Rule

**Privacy is hard, but it's coming at the application layer thanks to Noir.**

The L1 is transparent by design. Privacy happens in how you build on top of it — using commitments, nullifiers, zero-knowledge proofs, and privacy-preserving protocols. The tooling is reaching production quality in 2025-2026.

## What LLMs Get Wrong

### 1. "Just hash it"
LLMs suggest `keccak256(secret)` as a privacy solution. This hides the secret but the commitment is still linked to the sender's address. The onchain observer sees *who* committed, just not *what*. This is not privacy.

### 2. "Encrypt the data"
Encryption on a public chain raises immediate questions: Who holds the decryption key? If the key is onchain, it's not private. If it's offchain, you've introduced an availability problem. LLMs don't think through this tradeoff.

### 3. "Use a mixer"
Post-Tornado Cash sanctions, LLMs often conflate all privacy tools with mixers. Privacy Pools (0xbow) solved the compliance problem — you can prove your funds *don't* come from sanctioned sources without revealing your full history. This distinction matters legally and technically, and LLMs don't know it.

### 4. Commit-reveal is enough
LLMs know the commit-reveal pattern but miss the linkability problem: the reveal still comes from the same address that committed. True privacy requires breaking the link between the committing identity and the revealing/spending identity.

### 5. No awareness of the privacy stack
When asked to build something private, LLMs don't know about Noir, Privacy Pools, stealth addresses, or the commitment-nullifier pattern. They'll reach for off-chain computation or centralized solutions instead of the onchain privacy primitives that now exist.

## The Core Pattern: Commitments + Nullifiers

This is the atomic unit of onchain privacy. Everything else builds on it.

1. **Commit** from address A — publish `hash(secret, nullifier_preimage)` to a Merkle tree
2. **Prove membership** — generate a ZK proof that you know a secret corresponding to a leaf in the tree, without revealing which leaf
3. **Spend/act** from address B — submit the proof + a nullifier (derived from nullifier_preimage)
4. **Prevent double-spend** — the contract stores used nullifiers; same nullifier = rejected

The link between A and B is broken. The ZK proof proves you're *someone* in the set, the nullifier proves you haven't acted twice, and nobody can connect the two addresses.

**Reference implementation:** SpeedRunEthereum ZK Voting Challenge
- URL: https://speedrunethereum.com/challenge/zk-voting
- Uses Noir + LeanIMT (Lean Incremental Merkle Tree) + Scaffold-ETH 2
- Full flow: allowlist → commitment → Merkle proof → anonymous vote with nullifier
- Teaches the pattern end-to-end with working code

## The Tool: Noir

**Noir** is to privacy what Solidity is to smart contracts — a high-level language that compiles to zero-knowledge circuits.

- **By:** Aztec (https://aztec.network)
- **Docs:** https://noir-lang.org
- **Toolchain:** `nargo` (compiler/executor) + `bb` (Barretenberg proving backend)
- **Key capability:** Can generate a Solidity verifier contract — write your ZK circuit in Noir, compile it, deploy the verifier to Ethereum, and verify proofs onchain
- **Install:** `curl -L https://raw.githubusercontent.com/noir-lang/noirup/refs/heads/main/install | bash && noirup`

What makes Noir relevant for ethskills:
- Inputs are **private by default** (`pub` keyword to make public) — the right default for privacy
- Feels like normal programming, not circuit math
- Active ecosystem, production-grade (used in the SpeedRunEthereum challenge)
- Compiles to ACIR (Abstract Circuit Intermediate Representation), backend-agnostic

An LLM has basically zero knowledge of Noir syntax, patterns, or how to integrate it with Solidity contracts. This is a major blind spot.

## Production Privacy Tools (What Exists Today)

### 0xbow Privacy Pools
- **Status:** Live on Ethereum mainnet since March 2025
- **Volume:** ~$6M processed, 1,500+ users, 1,186+ withdrawals
- **Supports:** ETH, WBTC, USDC, USDT, DAI
- **Key innovation:** Privacy WITH compliance — users prove their funds don't originate from sanctioned sources using "association sets," without revealing full transaction history
- **Funding:** $3.5M seed (Nov 2025), EF-backed
- **Based on:** Vitalik Buterin / Jacob Illum / Ameen Soleimani privacy pools research paper
- **Why it matters:** This is the answer to "privacy tools get sanctioned." Tornado Cash couldn't distinguish clean from dirty funds. Privacy Pools can. An LLM doesn't know this exists.

### Stealth Addresses (ERC-5564)
- **Status:** Being integrated into Ethereum (detailed Feb 2026)
- **What:** Sender generates a one-time address for each payment using receiver's public meta-address. Receiver can find and spend from these addresses using their private viewing key.
- **Effect:** Receiving payments without linking them to your public address
- **LLM blind spot:** Total — LLMs don't know ERC-5564 exists or how stealth address cryptography works

### Railgun
- **Status:** Live on Ethereum, Arbitrum, Polygon, Base
- **TVL:** ~$70M through 2025, $2B+ processed
- **What:** Shielded DeFi — deposit tokens into a shielded pool, interact with DeFi protocols privately, unshield when needed
- **Model:** "Shield once, trade privately forever, unshield only when needed"
- **Uses:** ZK proofs for every action within the shielded pool

### Aztec
- **Status:** Privacy-first ZK-rollup L2, in development
- **What:** Full private smart contracts by default — not just private transfers, but private *computation*
- **Language:** Noir (the same language used for app-layer privacy)
- **Model:** Private execution + onchain verification. Different execution model from standard EVM.
- **Relevance:** The endgame for "privacy at the L2 level" vs. the app-layer approach of Privacy Pools/Railgun

## Protocol-Level Privacy (Coming)

### Glamsterdam Upgrade (H1 2026)
- **ePBS (enshrined Proposer-Builder Separation):** Protocol-level separation of block building
- **FOCIL / Big FOCIL:** Fork-choice enforced inclusion lists — censorship resistance at the protocol level
- **Encrypted mempools:** Transactions hidden until inclusion, preventing frontrunning and sandwich attacks (MEV privacy)
- Vitalik outlined this roadmap March 3, 2026 — covers censorship resistance, MEV mitigation, and network-layer privacy

### What this means for builders
Protocol-level privacy (encrypted mempools, FOCIL) protects the *transaction submission* layer. Application-level privacy (Noir, Privacy Pools, stealth addresses) protects the *data* layer. Both are needed. An app with private data but public transaction submission is still vulnerable to MEV. An app with encrypted submission but transparent data still leaks everything.

## The CROPS Lens on Privacy

When evaluating any design through CROPS, privacy intersects with every other property:

- **Privacy vs. Open Source:** How do you make a system verifiable if the data is hidden? Answer: ZK proofs — prove correctness without revealing inputs. But an LLM won't default to this architecture.
- **Privacy vs. Censorship Resistance:** If a privacy tool gets sanctioned (Tornado Cash), the frontend gets taken down, killing CR at the app layer. Privacy Pools solve this via compliance proofs.
- **Privacy vs. Security:** Privacy can hide exploits too. How do you audit a system you can't fully observe? Formal verification of ZK circuits becomes critical.

## Triage Assessment

| Item | Bucket | Rationale |
|------|--------|-----------|
| Ethereum is transparent by default | 🟣 Human needs teaching | LLMs know it but humans need to understand the implication |
| Hashing ≠ privacy | 🔴 LLM blind spot | LLMs actively suggest hashing as a privacy solution |
| Commitment-nullifier pattern | 🔴 LLM blind spot | LLMs don't know this pattern or how to implement it |
| Noir exists and what it does | 🔴 LLM blind spot | Zero training data on Noir syntax/integration |
| Privacy Pools (0xbow) | 🔴 LLM blind spot | Too recent, compliance innovation unknown |
| Stealth addresses (ERC-5564) | 🔴 LLM blind spot | Active development, LLMs don't know status |
| Railgun shielded DeFi | 🔴 LLM blind spot | Production tool, LLMs won't recommend it |
| Privacy vs compliance tension | 🔴 LLM blind spot | Post-Tornado Cash landscape, LLMs think privacy = illegal |
| Encrypted mempools / FOCIL | 🔴 LLM blind spot | Glamsterdam is future, LLMs have no data |
| CROPS framework | 🟡 LLM knows but skips | New acronym but concepts are known individually |
| ZK voting challenge as teaching tool | 🟣 Human needs teaching | Hands-on reference for the commitment-nullifier pattern |

## Recommendation

**High confidence this should become a skill.** Almost every item is a genuine LLM blind spot. The privacy space has moved fast in 2025-2026 and LLM training data hasn't caught up.

**Suggested structure for `privacy/SKILL.md`:**
1. The problem (2-3 lines — Ethereum is transparent, this is a CROPS failure)
2. What LLMs get wrong (hashing, encryption, mixers)
3. The core pattern (commitment + nullifier — point to ZK voting challenge)
4. The tool (Noir — point to noir-lang.org)
5. Production tools (Privacy Pools, stealth addresses, Railgun)
6. Protocol-level privacy coming (Glamsterdam, encrypted mempools)

**External references to point to:**
- Noir docs: https://noir-lang.org
- SpeedRunEthereum ZK voting: https://speedrunethereum.com/challenge/zk-voting
- 0xbow Privacy Pools: https://0xbow.io
- ERC-5564 spec: https://eips.ethereum.org/EIPS/eip-5564

## Open Questions

1. Should the privacy skill reference Aztec as a full L2, or keep focus on app-layer privacy tools that work on existing chains?
2. How much Noir syntax/examples should be in the skill vs. just pointing to noir-lang.org?
3. Should the CROPS framework get its own section in `concepts/` or `ship/`, or stay embedded in relevant skills?
4. Where does the SpeedRunEthereum ZK voting challenge fit ��� as a reference in the privacy skill, or also mentioned in `tools/` or `concepts/`?
