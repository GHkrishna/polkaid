## Application Demo UI
https://polka-id-hub.lovable.app/

# PolkaID: Decentralized Identity Layer on AssetHub

## Abstract
PolkaID is a decentralized identity (DID) solution built directly on **Polkadot’s AssetHub**, eliminating the need for standalone identity parachains. By deploying a lightweight **DID pallet** with precompiled contracts on AssetHub, PolkaID enables **any parachain or smart contract** to resolve and interact with DIDs natively. This simplifies identity management across the Polkadot ecosystem while leveraging the security of the **Relay Chain** and existing infrastructure.

---

## Motivation
Current decentralized identity implementations in Polkadot, such as [KILT Protocol](https://kilt.io/), operate as **dedicated parachains**. While robust, this model introduces overhead for teams who need only DID functionality:

- Developers must integrate separate parachains and RPCs.
- Smart contracts cannot easily resolve identities across parachains.
- Small ecosystems face complexity deploying their own parachains for simple identity use cases.

By integrating DIDs **into AssetHub**:
- We leverage AssetHub’s shared security and governance.
- Identity becomes a **native, interoperable primitive** for all parachains.
- We reduce infrastructure costs and complexity, making DID adoption easier.

---

## Design Overview
1. **DID Pallet on AssetHub**
   - Implements DID core operations (create, update, deactivate, resolve).
   - Stores DID documents and keys on AssetHub’s chain state.
   - Uses Substrate’s modular pallet architecture for extensibility.

2. **Precompiled Smart Contract Interface**
   - Exposes simple EVM-compatible functions for resolving and interacting with DIDs:
     - `getDid(address)`
     - `verifyDidSignature(did, data, signature)`
   - Enables **smart contracts** on parachains with EVM pallets to directly call DID methods.

3. **Cross-Chain Integration**
   - Uses **XCM** to allow parachains to reference AssetHub for identity operations.
   - Simplifies inter-parachain trust by centralizing DID resolution.

4. **Minimal Overhead**
   - No need for separate parachain governance or validators.
   - Reduces latency for DID queries (one-stop identity hub).

---

## How PolkaID Differs from KILT

| Feature                     | KILT Protocol                        | PolkaID on AssetHub                          |
|----------------------------|-------------------------------------|---------------------------------------------|
| Deployment Model           | Separate parachain                   | Integrated into AssetHub                    |
| Governance                 | Managed by KILT community           | Polkadot/OpenGov                            |
| Contract Integration       | Via parachain bridges/XCM           | Direct precompiled EVM calls                |
| Complexity for Developers  | Higher (parachain RPCs, bridging)   | Lower (single endpoint, AssetHub-native)    |
| Target Audience            | Enterprises needing dedicated ID infra | Ecosystem-wide devs needing lightweight DID |

---

## Example Workflow
1. User or dApp registers a DID via AssetHub.
2. DID document includes keys, service endpoints, and verification methods.
3. A smart contract on a parachain uses the precompile to:
   - Verify signatures from a DID.
   - Fetch the latest DID document.
4. Cross-chain dApps can authenticate users or entities without extra infrastructure.

---

## Benefits
- **Shared Security:** Relies on Polkadot Relay Chain security.
- **Ecosystem-Wide Interoperability:** Every parachain gets native DID support without running a DID parachain.
- **Developer Simplicity:** One endpoint for assets and identities.
- **Scalable & Extensible:** Future support for Verifiable Credentials, zkProofs, and revocation registries.

---

## Roadmap
1. MVP: DID pallet on AssetHub with basic CRUD operations.
2. Smart Contract Precompile: Expose DID resolution for contracts.
3. SDKs: TypeScript/Polkadot.js bindings for easy integration.
4. Advanced Features: Credential issuance, revocation, and selective disclosure.
5. Governance Proposal: Submit AssetHub upgrade to integrate PolkaID pallet.

---

## Vision
PolkaID makes decentralized identity a **first-class citizen of the Polkadot ecosystem**. By consolidating identity and assets into one hub, we simplify adoption for developers, improve composability for dApps, and create a truly interoperable foundation for Web3 identity.

---

### Tagline
*“One Hub for Assets and Identity. No extra parachains. No friction.”*

---

# Technical Review: PolkaID vs. KILT-Style Standalone DID Parachains

## 1. System Architecture

| Feature                         | **PolkaID (DID Pallet on AssetHub)**                                       | **KILT (Standalone DID Parachain)**                                       |
|--------------------------------|---------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Deployment Model                | Integrated **pallet** in AssetHub runtime                                 | Dedicated **parachain** built with Substrate                            |
| Core Functionality              | DID CRUD, verification, resolution via AssetHub’s runtime                 | DID CRUD, credential issuance, attestation, revocation, delegation      |
| Contract Interaction            | **Precompile** for EVM + native runtime APIs                             | Cross-chain XCM or RPC bridge required                                  |
| State Management                | Stored in AssetHub chain state (shared)                                   | Dedicated chain state per parachain                                     |
| Consensus & Security            | Polkadot Relay Chain validators secure AssetHub                          | Polkadot Relay Chain security + parachain collators                     |
| Upgrade Path                    | Polkadot OpenGov runtime upgrades                                        | Independent parachain governance                                        |

---

## 2. Performance and Latency

| Metric                         | PolkaID on AssetHub                                        | KILT Parachain                                                    |
|-------------------------------|-----------------------------------------------------------|-------------------------------------------------------------------|
| DID Resolution Latency        | **Single-hop** (query directly from AssetHub)              | Multi-hop (parachain RPC or XCM to KILT chain)                    |
| Smart Contract Integration    | Direct call to precompile (fast)                          | Requires bridge contracts or off-chain queries                    |
| Transaction Throughput        | Dependent on AssetHub throughput (optimized for assets)   | Independent throughput; may be higher if chain is lightly loaded |
| Finality                      | Polkadot GRANDPA (~12 sec)                                | Polkadot GRANDPA (~12 sec)                                       |

---

## 3. Security and Governance

| Aspect                        | PolkaID                                                   | KILT Parachain                                                    |
|------------------------------|-----------------------------------------------------------|-------------------------------------------------------------------|
| Security Model               | Shared Relay Chain security                               | Shared Relay Chain + parachain collator network                  |
| Attack Surface               | Lower (no separate chain infra)                           | Larger (separate collators, custom runtime bugs)                 |
| Governance                   | Polkadot OpenGov                                          | KILT Council & Stakeholders                                      |
| Upgrade Complexity           | Runtime upgrade via OpenGov (single governance pipeline)  | Independent parachain runtime upgrade process                    |

---

## 4. Developer Experience

| Factor                        | PolkaID                                                   | KILT Parachain                                                    |
|------------------------------|-----------------------------------------------------------|-------------------------------------------------------------------|
| Integration Simplicity       | One endpoint (AssetHub RPC); same chain as assets         | Requires connecting to multiple RPC endpoints                    |
| Tooling                      | Built on Substrate’s pallet model; precompiles for EVM    | SDKs exist, but multi-chain integration required                 |
| XCM Complexity               | Minimal (only for parachains reading DIDs)                | Essential for almost all DID interactions                        |
| Cost to dApp Devs            | Low (no parachain slot rental or extra RPC infra)         | Medium (slot auctions, RPC nodes, bridges)                       |

---

## 5. Economic and Ecosystem Trade-Offs

| Trade-Off                     | PolkaID on AssetHub                                       | KILT Parachain                                                    |
|------------------------------|-----------------------------------------------------------|-------------------------------------------------------------------|
| Infra Costs                  | Shared infra (cheaper to maintain)                        | Full parachain infra (collators, nodes)                          |
| Token Economy                | Relies on DOT/AssetHub economics                          | Separate KILT token economy (gas, governance)                    |
| Ecosystem Focus              | Identity as **primitive** for entire ecosystem            | Identity as a **service** (enterprises, partners)                |
| Growth Model                 | Lightweight; scales with AssetHub                         | Heavyweight; scales independently, more flexible features        |

---

## 6. Why AssetHub as an Identity Layer

- **Shared Security:** AssetHub is already secured by Relay Chain validators; no new validator set is needed.
- **Composability:** Developers can interact with assets *and* identity data on a single chain, simplifying UX and reducing bridging complexity.
- **Scalability:** Identity becomes a **base service** of the ecosystem (similar to how DNS is core infra on the internet) rather than siloed in an external parachain.
- **Lower Barrier to Entry:** Projects don’t need a full parachain slot or custom identity infra; they can bootstrap instantly by calling AssetHub precompiles.

---

## Risks & Limitations

| Risk                         | Mitigation                                                                 |
|-----------------------------|----------------------------------------------------------------------------|
| AssetHub runtime bloat      | Modular design; lightweight pallet and storage optimization                |
| Reduced feature scope       | Start with DID core spec; add credentials/revocation incrementally        |
| Governance bottlenecks      | Work with Polkadot OpenGov for smooth integration proposals               |
| Centralization of ID infra  | Governance and transparent standards will ensure neutrality               |

---

## Technical Summary

PolkaID **trades feature specialization for universal accessibility**. While KILT provides a feature-rich DID ecosystem (credentials, delegation, staking, attestation markets), PolkaID focuses on **identity resolution as infrastructure**, leveraging AssetHub’s secure, multi-asset context to give every parachain and smart contract access to a **trust-minimized identity layer** with minimal integration friction.

This makes PolkaID an **ideal lightweight identity solution for early-stage dApps, parachains, and cross-chain services** while leaving room for future expansion into Verifiable Credentials and zkProof integrations.

