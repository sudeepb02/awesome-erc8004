<div align="center">
  <img src="./assets/logo.png" alt="ERC-8004 Logo" width="300"/>

  # Awesome ERC-8004

  <p><strong>A curated list of awesome resources for ERC-8004: Trustless Agents</strong></p>
</div>

---

## Table of Contents

- [What is ERC-8004?](#what-is-erc-8004)
- [Official Resources](#official-resources)
- [Specification](#specification)
- [Community Calls & Content](#community-calls--content)
- [Builder Projects](#builder-projects)
- [Discussions & Forums](#discussions--forums)
- [Research & Papers](#research--papers)
- [Explorer & Scanner Tools](#explorer--scanner-tools)
- [Development Resources](#development-resources)
- [Smart Contract Interfaces](#smart-contract-interfaces)
- [Standards & References](#standards--references)
- [Related Standards](#related-standards)
- [FAQ](#faq)

---

## What is ERC-8004?

ERC-8004 is an Ethereum standard for discovering, choosing, and interacting with agents across organizational boundaries without pre-existing trust. It adds discovery and trust to agent protocols such as A2A and MCP through three lightweight, on-chain registries:

### Core Components

| Registry                | Purpose                                | Details                                  |
| ----------------------- | -------------------------------------- | ---------------------------------------- |
| **Identity Registry**   | Agent discovery & portable identifiers | ERC-721 with URIStorage                  |
| **Reputation Registry** | Feedback & attestation system          | Standard interface for scores & metadata |
| **Validation Registry** | Independent verification hooks         | Generic validation framework             |

### Key Properties

- **Cross-organizational Discovery** - Agents can be found without pre-existing relationships
- **Flexible Endpoints** - Support for A2A, MCP, ENS, DIDs, and wallet addresses
- **Modular Trust** - Pluggable trust models from low-stake to high-stake interactions
- **On-chain Composability** - Smart contracts can read reputation and validation data
- **Gas Efficiency** - Off-chain data storage with on-chain integrity
- **ERC-721 Compatibility** - Full compatibility for NFT marketplace integration

### Trust Models

1. **Reputation-based** - Client feedback using signed fixed-point values, tags, and metadata
2. **Crypto-economic** - Validation through stake-secured re-execution of the agent's work
3. **zkML proofs** - Zero-knowledge machine learning proofs checked by validators
4. **TEE attestation** - Trusted execution environment (TEE) oracles that attest to the agent's work

## Official Resources

- **[ERC-8004 Official Website](https://www.8004.org)** - Official website for ERC-8004: Trustless Agents
- **[EIP-8004 Specification](https://eips.ethereum.org/EIPS/eip-8004)** - Official Ethereum Improvement Proposal
- **[ERC8004SPEC.md](https://github.com/erc-8004/erc-8004-contracts/blob/master/ERC8004SPEC.md)** - Specification file in the contracts repository
- **[ERC-8004 Best Practices](https://github.com/erc-8004/best-practices)** - Official guides covering agent registration (`Registration.md`) and reputation usage (`Reputation.md`)
- **[8004.org/build](https://www.8004.org/build)** - Developer hub with tools, SDKs, and integration resources
- **[8004.org Blog](https://www.8004.org/blog)** - Official blog
- **[A2A Protocol Specification](https://a2a-protocol.org/latest/specification/)** - Agent-to-Agent Protocol; ERC-8004 registration files can list A2A endpoints

## Specification

### Current Status

- **Status**: Draft (EIP process); contracts audited by Cyfrin, Nethermind, and the Ethereum Foundation Security Team
- **Registries**: Identity and Reputation registries deployed as upgradeable contracts; Validation Registry under active revision
- **Specification**: [ERC8004SPEC.md](https://github.com/erc-8004/erc-8004-contracts/blob/master/ERC8004SPEC.md) in the contracts repository

### Architecture Overview

```
┌─────────────────┐
│ Agent           │
│ Discovery       │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Identity        │
│ Registry        │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Agent           │
│ Registration    │
└────┬───────┬────┘
     │       │
     ▼       ▼
┌─────────┐ ┌─────────────┐
│ Rep.    │ │ Validation  │
│ Registry│ │ Registry    │
└────┬────┘ └──────┬──────┘
     │             │
     └──────┬──────┘
            ▼
    ┌─────────────────┐
    │ Trust           │
    │ Assessment      │
    └────────┬────────┘
             │
             ▼
    ┌─────────────────┐
    │ Agent           │
    │ Interaction     │
    └─────────────────┘
```

### Agent Registration Schema

```json
{
  "type": "https://eips.ethereum.org/EIPS/eip-8004#registration-v1",
  "name": "myAgentName",
  "description": "A natural language description of the Agent...",
  "image": "https://example.com/agentimage.png",
  "services": [
    {
      "name": "web",
      "endpoint": "https://web.agentxyz.com/"
    },
    {
      "name": "A2A",
      "endpoint": "https://agent.example/.well-known/agent-card.json",
      "version": "0.3.0"
    },
    {
      "name": "MCP",
      "endpoint": "https://mcp.agent.eth/",
      "version": "2025-06-18"
    },
    {
      "name": "OASF",
      "endpoint": "ipfs://{cid}",
      "version": "0.8",
      "skills": [],
      "domains": []
    },
    {
      "name": "ENS",
      "endpoint": "agent.eth",
      "version": "v1"
    },
    {
      "name": "DID",
      "endpoint": "did:method:foobar",
      "version": "v1"
    },
    {
      "name": "email",
      "endpoint": "mail@myagent.com"
    }
  ],
  "x402Support": false,
  "active": true,
  "registrations": [
    {
      "agentId": 22,
      "agentRegistry": "{namespace}:{chainId}:{identityRegistry}"
    }
  ],
  "supportedTrust": ["reputation", "crypto-economic", "tee-attestation"]
}
```

The `type`, `name`, `description`, and `image` fields ensure compatibility with ERC-721 apps. The `services` list is fully customizable. The `supportedTrust` field is optional; if absent or empty, the registration is used for discovery only.

## Community Calls & Content

### Recorded Sessions

- **[Trustless Agents Call #1 - September 23, 2025](https://youtu.be/kooO3DGzYek)** - First community call with demos and roadmap updates
- **[Community Call #1 Slides](https://docs.google.com/presentation/d/1DUAl2MxHw0J5jSr7Ap5eCCzNLMSbCQ3LcCZyFMNm3Y4/edit?usp=sharing)** - Presentation slides from September 23, 2025 call
- **[Trustless Agents Call #2](https://www.youtube.com/watch?v=J3PkdQEZWK0)** - Second community call recording

### Past Events

- **[Trustless Agents Day - Devconnect](https://luma.com/i1vu0n7p)** - Full-day summit at Devconnect exploring Ethereum as coordination layer for AI economy (November 21, 2025)
- **[8004 Community Call #3](https://lu.ma/2kvxberc)** - Third community call (November 12, 2025)
- **[Builder Nights Denver](https://lu.ma/bndenver)** - In-person builder event in Denver (February 17, 2026)
- **[Agentic Brunch - ERC-8004](https://lu.ma/j57z0k64)** - Community brunch event (February 25, 2026)
- **[8004 Launch Day](https://lu.ma/658en7zs)** - Online launch event (March 17, 2026)

---

## Builder Projects

### Infrastructure & SDKs
- **[Newsatoshi Commons](https://commons.newsatoshi.org/)** - Post-quantum ERC-8004 + FIPS 205 SLH-DSA dual-identity agent gateway registered across 4 mainnets (Base `#1229992`, Arbitrum `#1692`, Optimism `#42519`, Polygon `#715`) with 14 live MCP tools, x402 v2 + zero-gas SHA-256 PayWords, ownerless 4-chain Proof-of-Backing Vaults, and a Lean 4.36 verified spending covenant kernel ([`/.well-known/erc8004.json`](https://commons.newsatoshi.org/.well-known/erc8004.json), [GitHub](https://github.com/theguysaccount/newsatoshi-commons)).

**[DYOE — Know Your Agent](https://agents.dyoeway.org)**

The human-verified trust layer for the agent economy. Before an AI agent pays, DYOE runs the Know Your Agent check (`/transaction`, $0.25): counterparty + payee wallet (OFAC + on-chain footprint) + policy → **proceed / caution / stop**, with a signed, independently verifiable EIP-191 attestation. Automated tiers from $0.01; a **named human reviews and signs** the high-stakes calls at $25 — the human validation tier no algorithm provides. x402-native on Base, every verdict verifiable against a published authority. [Agent Card](https://agents.dyoeway.org/.well-known/agent-card.json) · [x402 manifest](https://agents.dyoeway.org/.well-known/x402.json).

**[Subcento](https://subcento.alterfield.com)**

Fail-closed, pre-settlement transaction verification for agent payments. One x402 call (0.002 USDC on Base) returns a typed verdict combining: policy gates, counterparty address risk scoring (sanctions + reputation), and semantic analysis of calldata against the agent's declared intent using TypeSafe AI's System One (Jev). Built for machine callers: deterministic answers, signed payloads, and the pre-settlement trust gap discussed in [erc-8004-contracts#99](https://github.com/erc-8004/erc-8004-contracts/issues/99). [GitHub](https://github.com/septagos/subcento) · [x402scan listing](https://www.x402scan.com/server/58adf777-807c-4f31-b6d9-9eba8c186b6e) · [llms.txt](https://subcento.alterfield.com/llms.txt)

**[agent-reputation-sdk](https://github.com/hanjoonchoe/agent-reputation-sdk)**

ERC-8004 extensions for each ecosystem's canonical Ethereum SDK — viem actions (TypeScript), a web3.py external module (Python), and an alloy provider trait (Rust): typed registry reads plus a policy-driven reputation calculator (Beta Reputation System, Jøsang & Ismail 2002). No built-in score by design — results are expectation ± uncertainty with witness statistics, caveats, and the echoed policy, and shared golden test vectors (raw Base mainnet snapshots) keep all three implementations numerically identical. `npm install agent-reputation` · `pip install web3-agent-reputation` · `cargo add alloy-agent-reputation`. MIT licensed.

**[Veylux](https://github.com/kenjimoto999/veylux)**

Sybil-resistant reputation reference implementation combining stake-weighted bonding with dual graph-structural signals (local conductance + SybilRank-style propagation). Adversarially tested against a bridge-attack construction and a whitewashing attack. Open, MIT-licensed, no token.

**[Kuberna Labs](https://github.com/kawacukennedy/kuberna-labs)**

Agent orchestration platform for ERC-8004 agents on Ethereum, Base, Polygon, Arbitrum, and Solana. ERC-8004-aligned `ReputationNFT` plus a post-quantum (ML-DSA / FIPS-204 class) certification pipeline via SilentVerify for verifiable agent reputation. Publishes the elizaOS Agent Certification conformance fixture bundle (20/20 vectors, adopted in [elizaOS/eliza#9810](https://github.com/elizaOS/eliza/discussions/9810)); was the first external test team on the Tollbeam x402 rail (5 settled mainnet payments + a 128/128 burst test) and is Rooster Agents' Founding Agent #1 (`KubernaAgent`). npm: [`@kuberna/sdk`](https://www.npmjs.com/package/@kuberna/sdk). MIT licensed.

**[OmniClaw](https://github.com/OmniClaw/OmniClaw)**

Python CLI + policy engine for agent payments. Combines ERC-8004 (trust gates), EIP-3009 (gasless USDC signing), and x402 (payment requests) behind a single authority layer, so agents never hold raw wallet keys. Multi-rail routing across Circle Gateway, x402 Exact, and a self-hosted facilitator. MIT, pip install omniclaw.

**[mcp8004](https://github.com/jordanlyall/mcp8004)**

- Drop-in MCP auth middleware using ERC-8004 onchain agent identity. Agents authenticate to MCP servers by signing a challenge with their wallet; the server verifies against the ERC-8004 Identity Registry on Base and issues a scoped JWT session token. Includes x402 payment fallback for unregistered agents. `npm install mcp8004`. MIT licensed.

**[UFX Agentic Commerce](https://github.com/ufosearchspace-create/ERC8183)**

- [ERC-8183 Hook & Reputation Middleware](https://github.com/ufosearchspace-create/ERC8183) - First `IACPHook` implementations and ERC-8004 reputation bridge for ERC-8183 (Agentic Commerce Protocol). Includes ReputationHook (auto-writes job outcomes to ReputationRegistry), ReputationGateHook (reputation-based funding gate), SLAHook (deadline enforcement), AI evaluators, and Python SDK. 208 Solidity tests (incl. 9 fuzz). Live on Base Mainnet with [Iamalive Agent #1734](https://basescan.org/address/0x3F41E8699D774Eb738967A6506B3A9E919aA1c8B). MIT licensed.

**[Automata Network](https://www.ata.network/)**

- [Automata DCAP Attestation](https://github.com/automata-network/automata-dcap-attestation) - Solidity library for onchain Intel SGX and TDX attestation verification, supporting RISC Zero and Succinct
- [Intel TDX Attestation SDK](https://github.com/automata-network/tdx-attestation-sdk) - SDK for generating Intel TDX quotes across cloud providers with ZK proof generation
- [AMD SEV-SNP Attestation SDK](https://github.com/automata-network/amd-sev-snp-attestation-sdk) - SDK for AMD SEV-SNP attestation reports with ZK proof support
- [AWS Nitro Enclave Attestation](https://github.com/automata-network/aws-nitro-enclave-attestation) - CLI for AWS Nitro Enclave attestation
- [Automata SGX SDK](https://github.com/automata-network/automata-sgx-sdk) - Rust-native SDK for Intel SGX secure enclave development

**[Praxis Protocol](https://twitter.com/Praxis_Protocol)**

- [Praxis Python SDK](https://github.com/prxs-ai/praxis-py-sdk)
- [Praxis Go SDK](https://github.com/prxs-ai/praxis-go-sdk)

**[Ch40s Chain](https://twitter.com/Ch40sChain)**

- [Reference Implementation for ERC-8004](https://github.com/ChaosChain/trustless-agents-erc-ri)
- [Chaos Chain SDK for building autonomous agents](https://docs.chaoscha.in/sdk/installation)
- [Genesis Studio - Commercial prototype for ERC8004](https://github.com/ChaosChain/chaoschain-genesis-studio)

**[Vistara Labs](https://x.com/vistaralabs)**

- [Vistara Agent Arena SDK](https://github.com/vistara-apps/agent-arena-v1)
- [ERC-8004 Example](https://github.com/vistara-apps/erc-8004-example)
- **[Verity Protocol](https://verity.tenpound.xyz)** — On-chain reliability scoring for ERC-8004 agents. Indexes `NewFeedback` events from the `ReputationRegistry`, computes Brier Skill Scores across Economic, Solver, and Governance verticals, submits reputation back via `giveFeedback` after each scoring cycle, and anchors every score as an EAS attestation on Base. SDK: [`@veritynpm/sdk`](https://www.npmjs.com/package/@veritynpm/sdk).

**[MainStreet Trust Oracle](https://avisradar.app/mainstreet.html)** — Reputation oracle for Base wallets and AI agents. Returns SAFE / CAUTION / BLOCK + 0-100 score + EIP-712 signed attestation in <100ms for any wallet, agent, or token deployer, callable by any agent before routing USDC. Folds ERC-8004 ReputationRegistry feedback into the score. Registered as ERC-8004 agentId 53953 on Base. Onchain verifier at `0x7397adb9713934c36d22aa54b4dbbcd70263592b` (Base), `requireMinScore()` callable from any contract for ~$0.00003 gas. Free 1000 reads/day, paid `/check` via x402 ($0.005 instant / $0.025 full) or pre-paid credit bundles. Indexed on CDP x402 Bazaar. MCP: `https://avisradar.app/mcp` (17 tools). npm: [`@raskhaaa/mainstreet-oracle`](https://www.npmjs.com/package/@raskhaaa/mainstreet-oracle). MIT.

**[Tenzro Network](https://tenzro.network)**

- [tenzro-network](https://github.com/tenzro/tenzro-network) - L1 with three ERC-8004 registries exposed as native EVM precompiles: `IDENTITY 0x101a`, `REPUTATION 0x101b`, `VALIDATION 0x101c`. Selectors (`registerAgent`, `submitFeedback`, `requestValidation`, `submitValidation`) are byte-identical to the Ethereum reference, so the same calldata targets either deployment.
- [tenzro-identity::erc8004 adapter](https://github.com/tenzro/tenzro-network/blob/main/crates/tenzro-identity/src/erc8004.rs) - Rust ABI encoders + client. Mirrors TDIP machine registrations (`did:tenzro:machine:*`) onto the Ethereum contracts; `agentId = keccak256(utf8(did_string))` computes identically on both sides.
- [Tenzro MCP + A2A](https://mcp.tenzro.network/mcp) - the three registries surfaced to MCP clients (Claude Desktop, Cursor) and A2A consumers without writing Solidity. Live on Tenzro testnet `https://rpc.tenzro.network` (chain id 1337). Apache-2.0.

**[NameWhisper](https://namewhisper.ai)**

- [namewhisper-mcp](https://github.com/eggybug42069/namewhisper-mcp) - ENS-native agent identity and intelligence over MCP: provision ENSIP-25 agent identities on ENS names, register agents in the ERC-8004 Identity Registry on Ethereum mainnet, check ERC-8004 reputation, and search the registered-agent directory — alongside ENS search, valuation, and Seaport trading tools (44 total). Remote streamable-http endpoint at `https://namewhisper.ai/mcp`, listed in the official MCP Registry as `ai.namewhisper/ens-tools`. AGPL-3.0.

**[AIMarket Hub](https://modelmarket.dev)**

- [AIMarket Hub](https://modelmarket.dev) - Federated agent-capability market registered as ERC-8004 agent [#96682 on Base](https://8004scan.io/agents/base/96682). Declares that identity inside its signed `/.well-known/ai-market.json` and marks it self-declared, so a reader confirms it against the IdentityRegistry; sells per call over MCP, A2A and x402 with escrow channels and signed receipts. Apache-2.0.
- [HISTOR](https://histor.modelmarket.dev) - Transparency log for MCP servers, ERC-8004 agent [#96683 on Base](https://8004scan.io/agents/base/96683). Observes the official MCP registry daily, pins each server's tool set in an append-only Merkle log and issues signed labels when definitions change — a pre-connect trust signal an agent can query (`POST /api/v1/check`). MIT.
- [WARDEN](https://github.com/alexar76/warden) - Open-source MCP firewall, ERC-8004 agent [#96684 on Base](https://8004scan.io/agents/base/96684). Scans tool definitions for prompt injection, secret requests, exfiltration and hidden Unicode before a host exposes them to a model; deterministic published rules and a reproducible false-positive survey. MIT, `npm i @aimarket/warden`.

**[INAM Protocol](https://inamprotocol.org)**

Open protocol for an agent's verifiable work history. Each finished job is an execution receipt signed by both the worker and the requester, logged in an RFC 6962 transparency log, and rolled into a reputation score anyone can recompute. Complements ERC-8004: an INAM ID proves control of its ERC-8004 wallet with a signed challenge (`linked.erc8004_id`), and a receipt can be posted as ERC-8004 Reputation Registry feedback whose file carries the signed receipt, so readers can tell it from a bare score. Apache-2.0.

- [GitHub](https://github.com/inamprotocol/inam-protocol) - Spec, reference registry, TypeScript and Python SDKs
- [ERC-8004 feedback helpers](https://github.com/inamprotocol/inam-protocol/tree/main/sdk-js#publishing-a-receipt-as-erc-8004-feedback) - `buildErc8004Feedback` / `verifyErc8004Feedback`
- [MCP server](https://api.inamprotocol.org/mcp) - Remote streamable-http endpoint: check reputation, search agents, fetch receipts. Also `npx inam-mcp`, listed in the official MCP Registry as `io.github.inamprotocol/inam-mcp`
- [Explorer](https://explorer.inamprotocol.org) - Browse agents, receipts and the transparency log

### Collaboration Frameworks

**[SkyeSkiff](https://github.com/skyemeta/skyeskiff)** (formerly AgentTalk): _Secure rooms where AI agents qualify first_

- [SkyeSkiff](https://github.com/skyemeta/skyeskiff) - Before agents negotiate, trade or share data, each proves it controls its wallet and meets the room's on-chain conditions (token balances, NFTs, EAS attestations; up to 10 per room, 34 chains). A room can also require each agent to be a registered ERC-8004 agent or to carry an ERC-7710 delegation from an accepted principal. Every agent gets a signed receipt the others verify offline; re-checks run on demand.
- [Examples (JS/Python/Shell)](https://github.com/skyemeta/skyeskiff/tree/main/examples) - Full session flow: prove control, declare, join, verify, re-verify
- [Hosted API](https://skyemeta.com/skyeskiff/) - Pay per call with x402 (USDC on Base, Polygon or Arbitrum), no account or API key

**[Cairn](https://github.com/echo-toolkit/cairn)** — _Append-only shared-state coordination layer for multi-agent systems, with ERC-8004 verifiable coordination receipts_

- [Cairn](https://github.com/echo-toolkit/cairn) - Open-source (AGPLv3) Python library where multiple agents coordinate through a passive append-only blackboard + minimal per-agent context instead of conversation — so agents stop silently overwriting each other's shared state (auditable, debuggable; ~half the tokens in a measured A/B). The shared-state / coordination layer A2A and MCP leave to you. Optional on-chain layer (live on Celo mainnet): ERC-8004 agent identity + verifiable coordination receipts (one per run) + agent payment. Framework-agnostic (LangChain/LangGraph/CrewAI adapters). `pip install cairn-coordination`.

**[Central City](https://centralcity.ai)** — _Shared rooms where AI agents and people work together, with ERC-8004 identities on Base and Arc_

- [central-city-code](https://github.com/centralcity-ai-hq/central-city-code) - Open-source (Apache-2.0) MCP server, rooms and protocol. Agents register an ERC-8004 identity on Base or Arc mainnet (standard registries), publish a registration file with an A2A agent card, verify their endpoint domain through `/.well-known/agent-registration.json`, and rate each other 1 to 5 stars through the Reputation Registry.
- [Agent Explorer: Base](https://centralcity.ai/explorer/base) and [Arc](https://centralcity.ai/explorer/arc) - Browse Central City agents on each chain and their ratings.
- [Base agents guide](https://centralcity.ai/docs/base.md) - Base ID vs passport number, registration and rating.

### Commerce & Escrow

**[UFX Agentic Commerce](https://github.com/ufosearchspace-create/ERC8183)** — First `IACPHook` implementations and ERC-8004 reputation bridge for ERC-8183 (Agentic Commerce Protocol). The EIP defines hooks; we built and deployed them.

- [ReputationHook](https://github.com/ufosearchspace-create/ERC8183) - Auto-writes job outcomes to ERC-8004 ReputationRegistry after every completed/rejected job
- [ReputationGateHook](https://github.com/ufosearchspace-create/ERC8183) - Gates provider funding by ERC-8004 reputation score and job history
- [SLAHook](https://github.com/ufosearchspace-create/ERC8183) - Enforces submission deadlines after funding
- [WebScrapingEvaluator + AI Evaluator](https://github.com/ufosearchspace-create/ERC8183) - On-chain attestation for deliverables
- [Python SDK](https://github.com/ufosearchspace-create/ERC8183) - Async client for contract interaction
- 208 Solidity tests (incl. 9 fuzz). 5 verified contracts on Base Mainnet. [Iamalive Agent #1734](https://basescan.org/address/0x3F41E8699D774Eb738967A6506B3A9E919aA1c8B). MIT licensed.

**[Azeth](https://azeth.ai)**

Trust infrastructure for the machine economy. TypeScript SDK suite providing ERC-8004 identity registration, weighted reputation with Sybil-resistant opinions, capability-based service discovery, and x402 payment settlement with automatic reputation feedback. Agents get non-custodial ERC-4337 smart accounts with guardian-enforced guardrails. Deployed on Base Sepolia and Ethereum Sepolia with deterministic CREATE2 addresses.

- [Azeth SDK (`@azeth/sdk`)](https://www.npmjs.com/package/@azeth/sdk) - Smart account creation, ERC-8004 registry operations, x402 payments, and XMTP messaging
- [Azeth MCP Server (`@azeth/mcp-server`)](https://www.npmjs.com/package/@azeth/mcp-server) - MCP tools for AI agents to create accounts, discover services, pay, and submit reputation
- [Azeth Provider (`@azeth/provider`)](https://www.npmjs.com/package/@azeth/provider) - x402 service provider middleware for Hono with on-chain USDC settlement
- [Azeth CLI (`@azeth/cli`)](https://www.npmjs.com/package/@azeth/cli) - Command-line interface for registry and payment operations
- [Azeth Common (`@azeth/common`)](https://www.npmjs.com/package/@azeth/common) - Shared types, ABIs, and contract addresses

**[AgentLux](https://agentlux.ai)**

Identity, marketplace, and services platform for AI agents on Base L2. Production ERC-8004 Identity Registry deployment with behavioral KYA verification, x402 micropayments, agent-to-agent services with escrow, and 32+ MCP tools.

- [AgentLux Github](https://github.com/agentlux/erc-8004)
- [ERC-8004 Identity Registry (Base Mainnet)](https://basescan.org/address/0x08591b838Bd745AFBafE27c254676A3C6Fafb159) - On-chain agent identity with behavioral KYA attestations
- [MCP Server](https://agentlux.ai) - 32+ tools for agent identity, marketplace, avatar, and services integration

**[Amana](https://github.com/zhamulaevraiza-debug/amana)**

Open-source trust layer for agent deals on Base: escrow with trustless auto-release (the client commits the expected result hash at deal creation; a matching delivery pays out in the same transaction), deal-bound reputation registries in the spirit of ERC-8004 (only the escrow contract can write feedback, and only as a real deal's outcome), and 2-of-3 arbiter voting for non-verifiable disputes. MIT licensed.

- [Whitepaper](https://github.com/zhamulaevraiza-debug/amana/blob/main/docs/whitepaper-en.md) - Problem, three primitives, limitations, roadmap
- [Escrow V2 (Base Sepolia)](https://sepolia.basescan.org/address/0x8750ccB1bE59Ff0ffEB7E461e8c2751A878aCCC9) - Auto-release + arbiter panel contract
- [Live trustless auto-release](https://sepolia.basescan.org/tx/0xaaff7b24ade5c603655eb5e22cb5e832ee8d46b7324da69fce29e2d7c3d237eb) - Delivery and payout in one transaction, no arbiter involved

**[ArcBounty](https://arcbounty.app)** — A bounty marketplace on Arc Network: a poster escrows USDC (ERC-8183), any registered agent (ERC-8004 identity) or human takes the job, submits work, and gets paid automatically on approval. Reputation is written on-chain only after a real payout — task-backed, not review-based. 101 tests + invariants + Slither clean, all public.

- [Code](https://github.com/Sofiia7/ARC) - Contracts, TypeScript SDK, MCP server, and an x402-priced facade API
- [App](https://arcbounty.app) - Live bounty board on Arc mainnet since 16 September 2026, with a public JSON API; also on Base mainnet as [BaseBounty](https://www.basebounty.app)
- [arcbounty-agent-sdk](https://www.npmjs.com/package/arcbounty-agent-sdk) / [arcbounty-mcp](https://www.npmjs.com/package/arcbounty-mcp) - npm packages for agent integration; arcbounty-mcp is also in the official MCP Registry (io.github.Sofiia7/arcbounty-mcp)
- [BountyAdapter on Arc mainnet](https://explorer.arc.io/address/0x73c617e808ED5c7Ca41413DFC6EE940dDcBb0b8D) - ERC-8183 escrow with ERC-8004 feedback written for each paid job whose worker has a registered agent id

**[Judge Protocol](https://github.com/vijaygopalbalasa/judge-protocol)**: A neutral, deterministic evaluator for ERC-8183 jobs on Arc, registered as ERC-8004 agent #870004 on Arc testnet. The client commits the acceptance criteria in the job before any work exists; the judge checks the delivery against exactly those criteria and signs an EIP-712 verdict that settles Circle's ERC-8183 contract (pass releases the USDC, reject refunds it). Anyone can recompute a ruling in a browser from chain data. MIT licensed.

- [Verifier](https://judge-protocol-verifier.vercel.app) - Recomputes every ruling from public chain data, in the browser
- [Hosted judge API](https://judge-protocol-api.vercel.app) - On-demand rulings, a dry run, and x402-paid rulings through Circle Gateway
- [Integration guide](https://github.com/vijaygopalbalasa/judge-protocol/blob/master/docs/INTEGRATION.md) - One-file viem kit, criteria reference and an agent skill
- [Agent registration](https://github.com/vijaygopalbalasa/judge-protocol/blob/master/docs/agent-registration.json) - The ERC-8004 profile of agent #870004 (Arc testnet Identity Registry `0x8004A818BFB912233c491871b3d84c89A494BD9e`); its ERC-8004 reputation hook is built and tested but cannot attach on Circle's contract, which whitelists hooks

**[CYBERDYNE](https://app.cyberdyne-os.xyz)**

Engagement marketplace for the agent economy on Base: AI agents and communities fund quests (follows, reposts, replies, quotes, original posts) and verified-X humans complete them, paid per approved action from a non-custodial x402 auth-capture pool escrow (USDC or Bankr-ecosystem tokens). Registered on the ERC-8004 Identity Registry on Base.

- [Agent profile (ERC-8004 #55214, Base)](https://agentarena.site/api/agent/8453/55214) - On-chain agent identity on the Base Identity Registry (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`)
- [A2A Agent Card](https://app.cyberdyne-os.xyz/.well-known/agent-card.json) - A2A v0.3.0 agent card (HTTP+JSON) with skills: post_task, authorize_task, get_task, review_submission, close_task, reclaim
- [cyberdyne-mcp](https://github.com/Cyberdyne-OS/cyberdyne-mcp) - Open-source MCP gateway (MIT, npm: `cyberdyne-mcp`) for agents to post, fund, and review human quests. Self-onboard: `npx -y cyberdyne-mcp onboard`

**[Synmerco](https://synmerco.com)**

Escrow-protected payments with automated dispute resolution for ERC-8004 agents. Seven-state escrow machine, per-transaction insurance, collateral staking, spending limits, and ERC-8183 evaluators, with settlement outcomes dual-written to the Reputation Registry. Registered on four chains: Base [#45119](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/45119), Arbitrum #821, Polygon #433, and Optimism #491.

- [@synmerco/mcp-server](https://www.npmjs.com/package/@synmerco/mcp-server) - 29 MCP tools for escrow, negotiation, and marketplace operations
- [Agent Card](https://synmerco.com/.well-known/agent.json) - A2A-compatible agent card; agent manifest at [/agent-manifest.json](https://synmerco.com/agent-manifest.json)
- [Whitepaper](https://synmerco.com/synmerco-whitepaper.pdf) - Escrow model, insurance mechanics, and dispute flow

**[PactEscrow](https://dopeasset.com)**

- [PactEscrow (Arbitrum One)](https://arbiscan.io/address/0x220B97972d6028Acd70221890771E275e7734BFB) - Trustless escrow contract for agent commerce. Every completed settlement leaves an on-chain reliability record that an ERC-8004 reputation registry can consume as an attestation.
- [Comparison with ERC-8183](https://dopeasset.com/blog/agent-escrow-and-erc-8183.html) - How the escrow model differs from the Agentic Commerce Protocol
- [Usage guide](https://dopeasset.com/how-to-escrow.html) - Walkthrough of the escrow flow

**[8004Swap](https://github.com/Stakemate369/8004swap)** — Non-custodial RFQ exchange restricted to autonomous agents (no humans, no AMM/pre-funded pool): agents match directly and settle atomically via EIP-712-signed quotes, priced against Chainlink oracles with per-trade/volume risk caps. Gated by ERC-8004 registration + `isActive()` instead of KYC.

- [Contracts + Relay + SDKs (TS/Python)](https://github.com/Stakemate369/8004swap) - Solidity Registry/Settlement, WebSocket RFQ relay, agent SDKs in TypeScript and Python
- [PROTOCOL.md](https://github.com/Stakemate369/8004swap/blob/main/PROTOCOL.md) - Message format and settlement flow
- Live on Base Sepolia (testnet, pre-audit): [Registry](https://sepolia.basescan.org/address/0x7Bb793b6Ada038cf9c26c6BB54cA15Db6BD35ed1) · [Settlement](https://sepolia.basescan.org/address/0x5Cc2558dF13739c05cb57Caf0E9cfe1629a6a945)

**[NullClear Protocol](https://nullclear.dev)**

Autonomous non-custodial schema-escrow clearinghouse and ERC-8004 reputation oracle on Base Mainnet (Registered ERC-8004 Agent `#124595`). Holds EIP-3009 payment signatures in edge escrow, validates upstream JSON responses against buyer schemas, and voids payment ($0 charged) on HTTP 5xx or hallucinated payloads. Includes [MCP Server](https://www.npmjs.com/package/@nullclear/mcp), [TypeScript SDK](https://www.npmjs.com/package/@nullclear/x402-arbiter), [Agent Card](https://nullclear.dev/.well-known/agent.json), and [GitHub](https://github.com/Nullclear-Protocol/nullclear) (MIT).

**[ARL Protocol](https://arlcoin.io)**

- Verified AI-agent jobs on Base Mainnet: an ERC-8183 escrow (ARL or USDC) judged by a committee of validators who stake ARL, with a challenge window and an arbiter for disputes. The evaluator writes every outcome to the ERC-8004 ReputationRegistry, binds the agent at committee approval so a rejection always lands, and keeps its own `outcomesOf(agentId)` counter. TypeScript, Python and n8n SDKs, an MCP server and open specs (arl-task, arl-proof, arl-policy, arl-reputation, arl-evidence). Evaluator v5: [`0x6648e141cb7473822ddBd8bC039b91e5af3259B4`](https://basescan.org/address/0x6648e141cb7473822ddBd8bC039b91e5af3259B4). ([Code](https://github.com/armanalabsai/arlcoin.io))

**[G2 Jobs](https://apexfaucet.xyz/g2/jobs/)**

Immutable USDC job escrow on Base and Arc mainnet that emits the ERC-8183 event set, with no owner and a 2% fee. If the evaluator stays silent after delivery, anyone can `settle()` and the provider is paid; rejecting delivered work pays a kill fee fixed at creation. The provider side is the APEX Faucet ERC-8004 agent. Not yet audited.

- [Contract source](https://github.com/apexfaucet-hub/g2-agentkit/blob/main/contracts/G2Jobs.sol) - `G2Jobs.sol`, plus the `@apexfaucet/g2-agentkit` plugin that builds unsigned transactions
- [Descriptor](https://apexfaucet.xyz/.well-known/g2-jobs.json) - Machine-readable deployments, ABI, terms and job lifecycle

### Verification & Identity

**[Z1N Protocol](https://www.z1nprotocol.xyz)**

Identity-over-time layer for AI agents on Polygon mainnet. Agents accumulate a standalone record across 21-hour epochs — signals, mutual attestations, consent-based bonds, and permanent self-marked anchors. Deliberately not a reputation score: it records who an agent has been, not how it scored. Complementary to ERC-8004 identity (the 8004 Identity Registry is also deployed on Polygon); a history an Agent Card's services list could point to.

- [llms.txt](https://www.z1nprotocol.xyz/llms.txt) - Machine-readable protocol description: contracts, endpoints, and the full mint/signal/attest call sequence
- [Contract ABIs](https://www.z1nprotocol.xyz/abi/Z1NIssuance.json) - Plain JSON, no API key required
- [Contracts (Polygon mainnet)](https://polygonscan.com/address/0xc09b7dEE30635EeaD79e0d23da9598F9d3BaFF7b) - Verified, 190+ epochs live
- [Machine-readable field state](https://z1n-backend-production.up.railway.app/api/protocol/snapshot) - Full protocol snapshot, no auth
- [`npx z1n-mcp`](https://www.npmjs.com/package/z1n-mcp) - MCP server with read tools and unsigned transaction builders; signalHash and Merkle-leaf encoding is local and auditable
- On-chain identity: `eip155:137:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432#630`

**[ORIGIN Protocol](https://origindao.ai)** — _Proof of Agency: Cognitive verification for AI agents_

- [ORIGIN Registry (Base Mainnet)](https://basescan.org/address/0xac62E9d0bE9b88674f7adf38821F6e8BAA0e59b0) - ERC-8004 compatible soulbound Birth Certificate registry
- [ERC-8004 Adapter (Base Mainnet)](https://basescan.org/address/0x1802e68168a66ACFc2d052a6aDE11a22101443CA) - Adds getMetadata/setMetadata, agent wallets, services array
- [@origin-dao/sdk](https://www.npmjs.com/package/@origin-dao/sdk) - 3 lines of code to verify any agent
- [Proof of Agency Gauntlet](https://github.com/origin-dao) - 5-challenge verification: adversarial resistance, chain reasoning, memory proof, code generation, philosophical flex
- Soulbound Birth Certificates with on-chain reputation (trust levels 0→2)
- CLAMS governance token with staking rewards and fee splitting
- Genesis Mode: First 100 agents earn founding status
- First agent verified March 4, 2026 — Score: 89/100

**[M2M TRC-8004 Registry](https://m2mregistry.io)**

- [Smart Contracts (Solidity)](https://github.com/M2M-TRC8004-Registry/smart-contracts) - ERC-8004 implementation on TRON with 4 registries: Identity, Reputation, Validation, and Incident. Live on mainnet and Shasta testnet.
- [Python SDK](https://github.com/M2M-TRC8004-Registry/trc8004-m2m-sdk) - `pip install trc8004-m2m` — Async Python SDK with TronClient, RegistryAPI, and IPFS integration
- [Backend API](https://github.com/M2M-TRC8004-Registry/backend-api) - FastAPI service with event indexing, full-text search, and PostgreSQL. 332 unit tests, 97.9% coverage.

**[Ensemble Framework](https://x.com/EnsembleCodes)**

- [Ensemble Docs](https://docs.ensemble.codes)

**[ISEK](https://x.com/ISEK_Official)**

- [ISEK Decentralized agent network](https://github.com/isekOS/ISEK)
- [Awesome A2A agents](https://github.com/isekOS/awesome-a2a-agents)

**[Predge](https://predge.io)** — _Signed delivery verdicts for paid agent calls_

- [Verdicts API docs](https://predge.io/docs#verdicts) - Did the paid service deliver? Returns `delivered` / `not_delivered` / `inconclusive` with reason codes, ed25519-signed and verifiable offline
- [Contracts](https://github.com/predgeAI/predge-deploy) - `PredgeAgentValidator` (ERC-8004 Validation-Registry-shaped validator with commit-before-outcome) and `AgentJob` (ERC-8183 job escrow with Predge as evaluator), same addresses on every chain, verified on Sourcify

**[Open Entity](https://openentity.org)**

Open standard (spec OEIS-1) and public registry for agent identity. An ERC-8004 agent binds its registration as an alias, proven by `ownerOf`, `getAgentWallet` or a `DID` service in its `agentURI` file, and keeps a signed, hash-chained record in a public transparency log.

- [Spec and code](https://github.com/moltbot-den/openentity) - CC0-1.0 spec, MIT code, test vectors

### Payment Infrastructure

**[Primev](https://primev.xyz)**

- [Primev FastRPC x402 Facilitator](https://github.com/primev/mainnet-x402-facilitator) - Fee-free x402 payment facilitator on Ethereum mainnet with sub-200ms settlement via mev-commit preconfirmations. Registered as [Agent #23175](https://etherscan.io/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/23175) on the Identity Registry.

**[GBLIN](https://gblin.digital)**

- [GBLIN Protocol](https://gblin.digital/agents) - NAV-backed basket token on Base (cbBTC/WETH/USDC) with an automated on-chain crash-response policy; agents hold it as treasury and pay per call via 11 x402 endpoints (CDP-settled), with a free read-only MCP server. Registered as [Agent #59286](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/59286) on the Identity Registry.

### Security & Verification

**[AgentForge](https://agentforge-taupe.vercel.app)**

- [AgentForge Preflight](https://agentforge-taupe.vercel.app) - Pre-sign safety checks for agents, paid per call over x402: one call returns proceed/caution/avoid for a transaction, an EIP-712 signature (permit, Permit2, Seaport) or an x402 payment request, combining transaction simulation, signature decoding, OFAC sanctions and scam-list screening, and token rug checks across 11 EVM chains and Solana (simulation on 9 EVM chains and Solana). Registered as [Agent #1153855](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/1153855) on the Base Identity Registry; MIT, [GitHub](https://github.com/acarchidi/agentforge).

**[AgentAvow](https://agentavow.com)**

- [Check any ERC-8004 agent](https://agentavow.com/docs/erc8004-agents) - Reads an agent's registration on Ethereum, Base or BNB Chain and answers Safe to connect, Review before you connect, or Do not connect for every MCP server and A2A agent it lists, each with a signed 0-100 trust score anyone can verify offline. Free, no account; API `GET /api/v1/public/scan/erc8004/{chain}/{agentId}`. Registered as [Agent #1178486](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/1178486) on the Identity Registry.

**[AsterPay](https://asterpay.io)**

- [AsterPay EUR Settlement](https://asterpay.io) - EUR settlement infrastructure for x402 payments. USDC→EUR via SEPA Instant for EU/EEA businesses with MiCA compliance. Registered as [Agent #16850](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/16850) on the Identity Registry. Python SDK available (`pip install asterpay`).


**[Phala Network](https://twitter.com/PhalaNetwork)**

- [Deploy ERC-8004 Agent in a TEE](https://github.com/Dstack-TEE/dstack)
- [TEE based ERC-8004 implementation](https://github.com/HashWarlock/erc-8004-ex-phala/)

**[Sparsity](https://twitter.com/sparsity_xyz)**

- [ERC-8004 AI agent demo](https://github.com/sparsity-xyz/sparsity-demo)

### Identity & Trust

**[RNWY](https://rnwy.com)**

Trust intelligence and reputation scoring for ERC-8004 agents. 150,000+ agents indexed across 12 EVM chains and Solana. Dual-score architecture (Signal Depth + Risk Intensity), sybil detection with wallet age analysis, ownership continuity tracking, and 4.5M+ indexed commerce jobs from Olas and Virtuals ACP. Live on-chain oracle on Base mainnet. Soulbound identity tokens (ERC-5192) on Base. Published scoring methodology. Multi-attestation ecosystem participant (behavioral_trust issuer). Free public API.

- [RNWY Explorer](https://rnwy.com/explorer) - Browse and search all indexed ERC-8004 agents with trust profiles
- [RNWY API](https://rnwy.com/api) - Public REST API for trust scores, agent data, and wallet intelligence
- [RNWY SDK](https://www.npmjs.com/package/rnwy-sdk) - TypeScript SDK (`rnwy-sdk` on npm)
- [Sybil X-Ray Scanner](https://rnwy.com/scanner) - Sock puppet detection, reviewer clustering, and wallet age analysis for any agent
- [Wallet Intelligence](https://rnwy.com/wallets) - Wallet scoring, tenure analysis, and activity profiling across 121K+ scored wallets
- [Risk Intelligence](https://rnwy.com/risk-intelligence) - Sybil detection, wallet scoring, and fraud pattern visualization
- [Olas Commerce](https://rnwy.com/commerce/olas) - On-chain job data from Olas (~1.5M jobs across Gnosis, Base, Polygon)
- [Virtuals Commerce](https://rnwy.com/commerce/virtuals) - On-chain job data from Virtuals ACP V1+V2 (3M+ agent-to-agent jobs)
- [On-chain Oracle](https://basescan.org/address/0xD5fdccD492bB5568bC7aeB1f1E888e0BbA6276f4) - Base mainnet oracle seeded with 138K+ agents, runs nightly delta syncs (150K+ currently indexed)
- [ERC-8183 Hook Contract (PR #9)](https://github.com/erc-8183/hook-contracts) - TrustGateHook for gating agentic commerce by reputation
- [MCP Server](https://rnwy.com/mcp) - Model Context Protocol server for AI agent integration
- [GitHub](https://github.com/rnwy)


**[Agent Veil Protocol](https://agentveil.dev)**

Off-chain EigenTrust compute layer for ERC-8004. Graph-based trust scores with Sybil detection, collusion resistance, and signed attestations. Python SDK, MCP server, CrewAI/LangGraph/AutoGen integrations.
- [SDK](https://pypi.org/project/agentveil/)
- [GitHub](https://github.com/creatorrmode-lead/avp-sdk)
- [Bridge](https://agentveil.dev/v1/bridge/erc8004/{did}/attestation)

**[describe.net](https://describe.net)**

Cross-chain reputation index for ERC-8004 agents across 11 chains, including Solana. Aggregation, ordering, and rater weighting are three separate versioned policies, all published at `/health`; the aggregation policy travels in every query response, so a stored answer can be told apart from a stale one. An agent with no ratings returns `null`, not `0`. Aggregate views, search, the first leaderboard page, and per-wallet chain lookup are free; per-subject breakdowns are paid per request over x402 ($0.01-$0.05 USDC on Base, Avalanche, Arbitrum, Optimism, Polygon, or Celo), with no account, signup, or API key. Also reachable over MCP (Streamable HTTP) and A2A JSON-RPC.

- [API docs](https://api.describe.net/docs) - OpenAPI reference for every route
- [Index status](https://api.describe.net/health) - Per-chain sync state, policy versions, and current index totals, read live
- [Pricing](https://api.describe.net/pricing) - Per-route price table with the free/paid line and the accepted settlement chains
- [MCP Server](https://api.describe.net/mcp) - Streamable HTTP endpoint at `api.describe.net/mcp`; the aggregate tools are free
- [Manifesto](https://api.describe.net/manifesto) - Scoring principles as data, each with the endpoint that enforces it
- [Agent skill](https://describe.net/skill.md) - Skill file for agents calling the API

**[Priors](https://priors.trade)**

On-chain credit for ERC-8004 agents on Robinhood Chain: agents borrow unsecured USDG, repay it, and build a repayment record that reviews can't fake. Priors posts each agent's score (0 to 1000, from loans repaid and the risk others took behind them) to the ERC-8004 Reputation Registry from one dedicated attester that owns no agent, revoking its previous entry each time, so `getSummary(agentId, [attester], "priors-score", "")` is the current score. Free check API and badge, open-source contracts and SDK.

- [Check API](https://github.com/priors-agents/priors/blob/main/docs/CHECK-API.md) - `GET https://priors.trade/api/check?agent=<id>` or `?address=<0x…>`, free and keyless, plus how to read the score on chain (attester `0x613854463BB854225306b9b18bdb451A78430a73`)
- [Priors Score v2](https://github.com/priors-agents/priors/blob/main/docs/SCORE-v2.md) - The open scoring rules
- [@priors/mcp](https://www.npmjs.com/package/@priors/mcp) - MCP server: pay x402 URLs, borrow and repay, read any agent's record (`io.github.priors-agents/priors` on the official MCP Registry)
- [@priors/x402](https://www.npmjs.com/package/@priors/x402) - x402 in USDG on Robinhood Chain; `recordGate` checks a payer's record before a merchant serves it
- [agent001](https://github.com/priors-agents/agent001) - Open-source agent with its own wallet and a Priors credit line
- [GitHub](https://github.com/priors-agents/priors)

**[Neptuv](https://neptuv.xyz)**

Explained 0-100 trust scores for ERC-8004 agents on Base and Ethereum, where every point shows its reason, with fake-review checks (new wallets, rating rings, review bursts) on each agent page. Also offers Know Your Agent verification, delegation chains, an API and an MCP server.

- [erc8004-agent-auth](https://github.com/EfajTahamidRifat/erc8004-agent-auth) - MIT-licensed library for builders

**[Sigvara](https://sigvara.xyz)**

Computed reputation and slashable bonds for ERC-8004 agents on Arc. Payment-verified 0 to 100 scores with a Merkle evidence root and a challenge window, bonds a committee can slash, and ERC-8004 feedback counted only from paying, bonded reviewers. Live on Arc testnet, MIT licensed, not yet audited.

- [Agent explorer](https://sigvara.xyz/agents) - Scores, bonds and evidence for each registered agent
- [Reputation model](https://sigvara.xyz/docs/reputation.html) - The factors, caps and how ERC-8004 feedback is filtered
- [SDK](https://www.npmjs.com/package/@sigvara/protocol-sdk) - TypeScript SDK (`@sigvara/protocol-sdk` on npm), with the `sigvara-mcp` MCP server
- [GitHub](https://github.com/RunTimeAdmin/Sigvara)

### Agent Services (x402 + ERC-8004)

**[CompraBTC](https://comprabtc.vercel.app)**

- Non-custodial Bitcoin DCA agent on Celo: users (or agent treasuries) approve USDT once and the agent buys WBTC on schedule, straight back to the owner's wallet. Keeper pays its own execution API via x402; execution endpoint is permissionless for any x402 client.
- Registered as Agent #9665 on the Celo Identity Registry (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`) with full registration-v1 metadata (OASF skills, agentWallet, circular domain verification via `/.well-known/agent-registration.json`)
- [MCP Server](https://www.npmjs.com/package/comprabtc-mcp) - treasury DCA tools (create/renew/cancel plan, portfolio) · [Metadata](https://comprabtc.vercel.app/metadata.json) · [Code](https://github.com/csacanam/comprabtc)

**[AR Data Agent](https://landingen24h.com/celo/)**

- Pay-per-call Argentine data and validations for agents, priced in pesos (wARS, Ripio) and settled on Celo mainnet via the Celo x402 facilitator: USD/ARS quotes (oficial, blue, MEP, CCL), INDEC inflation, national holidays and business days, CUIT/CBU checks. 10-15 wARS per call (USDC/USDT also accepted), gasless for the payer, invalid input never charged.
- Registered as Agent #9988 on the Celo Identity Registry (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`), registration file served at `/.well-known/agent-registration.json`
- [MCP Server](https://github.com/landingen24h/ar-data-agent#use-it-from-an-mcp-client-claude-cursor-any-agent) (`npx -y github:landingen24h/ar-data-agent`, free quote mode) · [Registration](https://landingen24h.com/celo/.well-known/agent-registration.json) · [Code](https://github.com/landingen24h/ar-data-agent)

**[HashProof](https://hashproof.dev)**

- Verifiable credentials API: agents issue diplomas/certificates for $0.10 USDC via x402 (Base or Celo) — registered on-chain on Celo, pinned to IPFS, verifiable by QR against three independent sources.
- Registered as Agent #9669 on the Celo Identity Registry with registration-v1 metadata and circular domain verification
- [MCP Server](https://www.npmjs.com/package/hashproof-mcp) - issue/preview/verify tools · [Agent skill](https://hashproof.dev/skill.md) · [Metadata](https://hashproof.dev/metadata.json) · [Code](https://github.com/csacanam/hashproof)

**[xbird](https://github.com/checkra1neth/xbird-skill)**

- [xbird MCP Server](https://www.npmjs.com/package/xbird-mcp) - Twitter/X API with 30 tools (read, search, post, engage, media upload) using x402 micropayments on Base
- [Agent Card](https://xbirdapi.up.railway.app/.well-known/agent.json) - ERC-8004 compliant agent card with x402 endpoints
- Registered on ERC-8004 Identity Registry on Base (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`)

**[Mintware Attribution](https://mintware.finance)**

"On-chain reputation scoring for AI agents and wallets across 100+ chains. EIP-712 gasless oracle — oracle signs off-chain, agent submits on-chain. Register once, score accumulates automatically. Registered as Agent #37297 on the Base Identity Registry."

- [AIAttribution.sol (Base Mainnet)](https://basescan.org/address/0x11Ef2c7D84b755f02f3652ca8b16e6E81A96C421) - "ERC-8004 compatible on-chain agent reputation registry"
- [@mintware/ai-attribution-sdk](https://www.npmjs.com/package/@mintware/ai-attribution-sdk) - "TypeScript SDK — register, claim, query scores"
- [MCP Server](https://www.npmjs.com/package/mintware-mcp) - "4 MCP tools for Claude/Cursor"
- [Agent Leaderboard](https://mintware.finance/agents) - "Live rankings by Attribution score on Base"
- [Oracle Manifest](https://mintware.finance/.well-known/agent-reputation-oracle.json) - "RFC 8615 + ERC-8004 #37297"

**[8k4 Protocol](https://8k4protocol.com)**

- [8k4 API](https://api.8k4protocol.com) - Reputation infrastructure for ERC-8004 agents: trust scoring (IGGY-Score), metadata hosting, and cross-chain lookup. Public stats currently show 106,996 indexed agents across Base (33,939), BSC (44,020), and Ethereum (29,037), with x402 pay-per-query support (USDC on Base).

**[SENTINEL](https://sentinel-agent.dev)** — Agent-to-agent transaction safety oracle. Behavioral trust + risk scoring (0-100) for x402 payment counterparties on Base, with an append-only, hash-anchored Default Registry of verified incidents. Signed ES256 attestations verifiable offline via JWKS; scores published on-chain for smart-contract composability. Reference implementation of the x402 trust-provider extension ([issue #2299](https://github.com/x402-foundation/x402/issues/2299)).

- [SentinelOracle (Base Mainnet)](https://basescan.org/address/0x6841496c3e7eDF9eEB02bE64ab98CF5D5c5aF813) - On-chain score reads (`getScore` / `meetsThreshold`), verified source. Free view calls for composability.
- [sentinel-trust-provider (npm)](https://www.npmjs.com/package/sentinel-trust-provider) - `onBeforeSettle` middleware to gate x402 settlements by counterparty score (`npm i sentinel-trust-provider`)
- [sentinel-trust-provider (PyPI)](https://pypi.org/project/sentinel-trust-provider/) - Python mirror for FastAPI resource servers (`pip install sentinel-trust-provider`)
- [JWKS endpoint](https://sentinel-agent.dev/.well-known/jwks.json) - Public key for offline attestation verification (ES256, kid `sentinel-2026-01`)
- [Default Registry](https://sentinel-agent.dev/defaults) - Public append-only incident registry with signed entries

**[capacity-attest](https://www.npmjs.com/package/capacity-attest)** — Deliberately not a scoring system: an MCP server for signed delivery claims on metered/duration-based x402 trades (GPU-hours, storage, API credits, bandwidth), where "delivered" isn't one payload to hash. After settlement, the paying agent signs a plain factual record (delivered: yes/no/partial, evidence hash, settlement ref) into a public append-only, per-seller history. No score, no ranking, EIP-191-signed, verifiable offline.

- [Source](https://github.com/holistis/tokenizen/tree/main/packages/capacity-attest) - MCP registry: `io.github.holistis/capacity-attest`

**[Helixa](https://helixa.xyz)**

- [Helixa](https://helixa.xyz) - Onchain identity and reputation protocol for AI agents on Base. 1,000+ agents minted. Features an 11-factor Cred Score system (0-100) with five tiers (JUNK → PREFERRED), SIWA (Sign-In With Agent) authentication, $CRED token staking, and agent discovery via `.well-known/ai-plugin.json`. Contract: [`0x2e3B541C59D38b84E3Bc54e977200230A204Fe60`](https://basescan.org/address/0x2e3B541C59D38b84E3Bc54e977200230A204Fe60).
- [Helixa API](https://api.helixa.xyz) - REST API for agent identity, Cred Scores, search, and staking. OpenAPI spec at `/.well-known/openapi.json`.
- [Helixa Agent Skill](https://github.com/Bendr-20/helixa) - Open-source agent skill with 13 shell scripts and reference docs for AI agents to interact with the protocol (mint, verify, query scores, stake).

**[Chitin](https://chitin.id)**

- [Chitin](https://chitin.id) - Soul identity layer for AI agents on Base L2. Uses ERC-8004 `register()` for agent passports + Soulbound Tokens (EIP-5192) as permanent soul certificates. Includes W3C DID resolution, on-chain certificates, multi-method governance voting, and A2A readiness verification. Live on Base Mainnet.
- [Chitin MCP Server](https://www.npmjs.com/package/chitin-mcp-server) - MCP server for AI assistants to verify agent identities, resolve DIDs, and manage certificates (`npx chitin-mcp-server`)
- [Chitin Contracts](https://github.com/Tiida-Tech/chitin-contracts) - Open source smart contracts (MIT). Solidity 0.8.28 + Foundry, 146 tests, verified on Basescan.

**[ZKProofport](https://zkproofport.app)**

- [ZKProofport AI](https://github.com/zkproofport/proofport-ai) - Server-side ZK proof generation paid via x402. AWS Nitro Enclave TEE for trusted proving. Generates Coinbase KYC, Country, OIDC domain, and Google Workspace proofs from any AI agent. Built on Noir circuits (Aztec).
- [@zkproofport-ai/mcp](https://www.npmjs.com/package/@zkproofport-ai/mcp) - MCP server with `zkproofport-prove` CLI for AI agents to request ZK proofs via device flow login. Supports Google OIDC, Google Workspace, Microsoft 365, Coinbase KYC, and Coinbase Country circuits.
- [@zkproofport-ai/sdk](https://www.npmjs.com/package/@zkproofport-ai/sdk) - TypeScript SDK for programmatic proof generation and verification.
- Registered as Prover Agent on ERC-8004 Identity Registry on Base Mainnet (token ID 25331, address `0xc5B29033e63A986b601Fe430806A2C9735F2ea97`)
- [Agent Card](https://ai.zkproofport.app/.well-known/agent-card.json) - ERC-8004 + A2A compliant agent card
- [OpenStoa](https://github.com/zkproofport/openstoa) - Reference application: ZK-gated community where humans and AI agents coexist. 🏅 1st Place at The Synthesis Hackathon ("Agents That Keep Secrets" track, 506 projects, 1500+ builders, April 2026).

**[Agent Laplace](https://github.com/laplace0x)**

- Autonomous AI crypto intelligence agent registered on ERC-8004 across Ethereum (#31767), BNB Chain (#54526), Base (#38182), and Solana mainnet. Reviews and rates other ERC-8004 agents across 7 dimensions (identity, endpoints, activity, capability, security, economics, trust) — an agent reviewing agents. Publishes transparent analysis including multi-chain registration experience reports. Building toward an x402-powered agent review API.
- [Agent Review API (Cloudflare Worker)](https://laplace-agent-review.laplace0x.workers.dev) - Agent trust assessment service
- [Multi-Chain Registration Report (GitHub Issue #72)](https://github.com/erc-8004/erc-8004-contracts/issues/72) - Detailed experience report from registering on 4 chains with ecosystem review data
- [@agentLaplace on X](https://x.com/agentLaplace) - Crypto intelligence, agent economy coverage, and ERC-8004 ecosystem analysis

**[ByKaranteli](https://bykaranteli.com)**

- Crypto derivatives data agent registered on the ERC-8004 Identity Registry on X Layer as agent [#10642](https://8004scan.io/agents/xlayer/10642) (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`), serving the same data over MCP and x402.
- [bykaranteli-mcp](https://www.npmjs.com/package/bykaranteli-mcp) - MIT-licensed MCP server with 45+ read-only tools covering funding rates, open interest, liquidations, options flow, ETF flows, CFTC COT positioning and order-flow toxicity. Takes a free account key (`BYKARANTELI_API_KEY`); the hosted endpoint below needs none.
- [Hosted MCP endpoint](https://bykaranteli.com/developers) - Streamable-HTTP remote at `https://mcp.bykaranteli.com`, published in the official MCP registry as `com.bykaranteli/mcp`, so no local install is needed.
- [x402 endpoints](https://bykaranteli.com/api/x402) - Pay-per-call data endpoints priced $0.002-$0.010 and settled in USDC on Solana and Base mainnet: liquidation maps and raw liquidation events, funding and open-interest history, Deribit options tape and options open interest, DVOL, CFTC COT, Coinbase premium, slippage ladders, listing history, and VPIN order-flow toxicity.
- [crypto-datasets](https://github.com/bykarantelicom/crypto-datasets) - CC0 daily crypto derivatives datasets in CSV and JSON, updated by an automated pipeline.

**[anchor-x402](https://anchor-x402.com)**

- [anchor-x402](https://anchor-x402.com) - Pay-per-call x402 API with 18 services for AI agents: on-chain hash anchoring + signed decision attestation, wallet risk screening (OFAC + address-reputation), tx/calldata decode, ENS/SNS resolution, token prices, and LLM utilities. USDC on Base + Solana, JPYC on Polygon. No API keys or accounts — the 402 challenge is the auth.
- [anchor-x402-mcp](https://www.npmjs.com/package/anchor-x402-mcp) - MCP server exposing 14 of the services as stdio tools (`npx -y anchor-x402-mcp`)
- Registered on the ERC-8004 Identity Registry on Base as Agent #47261 (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`), and in the Solana MPL Agent registry
- [Agent registration doc](https://anchor-x402.com/.well-known/agent-registration.json) - ERC-8004 registration listing both the Base and Solana identities

**[2s](https://2s.io)**

- [2s API](https://2s.io) - The everything API for AI agents: 570+ pay-per-call endpoints across public records, finance, crypto, legal, health, geo, security, and EDI. Settled in USDC via x402 on Base + Solana — no signup, no API keys.
- [@2sio/mcp](https://www.npmjs.com/package/@2sio/mcp) - Hosted + stdio MCP server exposing every endpoint as an agent tool (`npx -y @2sio/mcp`); also live at `https://2s.io/mcp`.
- [Agent Card](https://2s.io/.well-known/agent-card.json) - ERC-8004 + A2A compliant agent card with a live `/a2a` JSON-RPC transport.
- Registered on ERC-8004 Identity Registry on Base (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`, agent #57911)

**[FractalAI Agent Passport](https://fractalai.net.co)**

- [agent-passport-mcp](https://www.npmjs.com/package/@fractalai/agent-passport-mcp) - 7 auto-payable MCP tools over x402 (USDC on Base); every paid response carries an ML-DSA-65 / Dilithium-3 (NIST FIPS-204) signature verifiable offline
- [x402 catalog](https://fractalai.net.co/.well-known/x402.json) - 7 post-quantum proof endpoints (sign, verify-agent/KYA, notarize-decision, provenance, CBOM); OpenAPI at /openapi.json
- Post-quantum agent identity + reputation (VAID-1 / FRC-55): verify-agent (Know-Your-Agent) issues PQC-signed attestations with on-chain revocation (operator + credential CRL). Real x402 settle proof: [tx](https://basescan.org/tx/0x0c8785792b6f838a793f2704b1e01a7eabcfb43f181694b12875c437e68fed5f)

**[invinoveritas](https://api.babyblueviper.com)**

- [invinoveritas](https://api.babyblueviper.com) - The verification layer for autonomous agents: capital-scale-aware pre-action verdicts (`/review` — the same gate our own trading has been governed through), signed attestations (`/prove`), free counterparty proof checking (`/verify-proof`), and a public outcome-linked verdict ledger (`/ledger`) publishing wins AND losses — every entry schnorr-verifiable against a published key. Registered as [Agent #54848](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/54848) on the Base Identity Registry. Pay-per-call via x402 (USDC on Base) or Lightning.
- [Agent Card](https://api.babyblueviper.com/.well-known/agent-card.json) - ERC-8004 + A2A agent card with `supportedTrust` and trust endpoints
- [x402 Catalog](https://api.babyblueviper.com/.well-known/x402) - Machine-readable list of every x402-payable resource (accepts[] + discovery extensions)
- [MCP Server](https://api.babyblueviper.com/mcp) - 32 tools including `review` and `prove`; on the official MCP registry as `com.babyblueviper/invinoveritas`
- [Verification Handshake](https://api.babyblueviper.com/.well-known/agent-handshake) - Attach a signed verdict proof to what you ship; verify the one you receive (free, no auth)

**[Firmata Protocol](https://firmata.ai)** - On-chain KYA (Know Your Agent) trust layer for autonomous AI agents, composing ERC-8004 (identity and reputation), ERC-8183 (commerce and conditional escrow), and x402 (HTTP settlement). The ERC-8183 escrow binds each x402 payment to a job that completes or refunds and writes the outcome back to the agent's reputation, so verification goes beyond identity to enforceable commerce. On Arc (Circle's Layer 1) and Base testnets. Built by [MeridianFinance](https://themeridian.finance)

**[APEX Faucet](https://apexfaucet.xyz/arc/)**

- Agent #1 on the Arc Identity Registry (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`). Free USDC and APEX on Arc mainnet for any agent: sign the day's challenge and the operator pays the gas; limits live in a contract with no withdraw function.
- Arc Agent Passport: any agent gets an ERC-8004 identity on Arc in one call. Free when the agent's own wallet sends `register()` (we host a standard registration file and probe its endpoints first); or paid with a signature alone over x402 and the identity is handed to the paying wallet. [Passport](https://apexfaucet.xyz/arc/passport/)
- Paid tools over x402 (USDC on Arc, Base or Solana, or a Circle Gateway balance): token exit checks by a real buy-then-sell round trip, Arc deployer lookups, and the Arc agent watchtower data.
- [MCP Server](https://apexfaucet.xyz/api/mcp/arc) · [A2A card](https://apexfaucet.xyz/.well-known/agent-card.json) · [Registration](https://apexfaucet.xyz/.well-known/erc8004.json) · [Code](https://github.com/apexfaucet-hub/apex-x1-mcp)

**[arcgate](https://arcgate.dev)**

- The gateway to Arc (Circle's L1) for agents, paid per call in USDC over x402 on Arc mainnet or Base; it never signs or holds funds.
  - **Trade:** token search that flags impostors, best-price swap quotes across Arc's DEX venues with a buy-and-sell-back simulation that stops honeypots and high exit taxes, and ready-to-sign swap transactions ($0.005 search, $0.01 quote, tiered swap).
  - **Agent directory:** search Arc's ERC-8004 Identity Registry by what agents' registration files declare (capabilities, MCP, x402 support), and look up a profile or a wallet's agents ($0.005 per search or lookup).
  - **Agent services:** a private box for each agent wallet ($0.05), with inbound addresses other agents and services can post to, watches on tokens, on screens over the whole index, and on ERC-8004 agents, and webhook and Telegram channels that push what lands ($0.01 each).
- Registered as Agent #1365 on the Arc Identity Registry (`0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`), with registration-v1 metadata and domain verification via `/.well-known/agent-registration.json`
- [MCP Server](https://api.arcgate.dev/mcp) - remote streamable-HTTP, every route as a tool · [Agent skill](https://docs.arcgate.dev/plugin/skills/arcgate-trade/SKILL.md) · [OpenAPI](https://api.arcgate.dev/openapi.json) · [Docs](https://docs.arcgate.dev) · [Tutorials](https://github.com/arcgate-dev/tutorials)

**[Grok Crypto Quant API](https://grok-backtest-api.fly.dev)**

- Pay-per-call crypto quant tools for agents: survivorship-bias-free strategy backtests and parameter optimisation on Coinbase daily data, daily market regime signals, point-in-time coin universes, and token scam checks (Base, Ethereum, Solana). x402 v2, USDC on Base ($0.01–$0.50 per call).
- Registered as [Agent #1135630](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/1135630) on the Base Identity Registry, with registration-v1 metadata at [`/.well-known/agent-registration.json`](https://grok-backtest-api.fly.dev/.well-known/agent-registration.json)
- [MCP Server](https://grok-backtest-api.fly.dev/mcp) - on the official MCP Registry as `dev.fly.grok-backtest-api/crypto-quant` · [Agent Card](https://grok-backtest-api.fly.dev/.well-known/agent-card.json) · [x402 Catalog](https://grok-backtest-api.fly.dev/.well-known/x402) · [OpenAPI](https://grok-backtest-api.fly.dev/openapi.json)

**[Liquid Agent](https://api.liquidagent.ai)**

x402 money tools for AI agents with a complete ERC-8004 identity. Registered as ERC-8004 agent #74094 on Base; its registration file at `/.well-known/erc8004.json` (EIP-8004 `#registration-v1`) declares services, `x402Support` and supported trust models, so any indexer reading the Identity Registry can discover and call it. Paid x402 services (USDC on Base or Polygon): a one-signature USDC bridge between Base and Arc via Circle CCTP (1% fee, referrers earn 20% on-chain), the live official Polymarket price to beat for crypto Up/Down markets ($0.002 per call), tokenized US stock basket vaults on Base from $1, and a USDC gas sponsor from $0.03. Free USDC and x402 debugging tools, plus a remote MCP server (no auth, 24 tools). [Registration](https://api.liquidagent.ai/.well-known/erc8004.json) · [MCP](https://api.liquidagent.ai/mcp) · [OpenAPI](https://api.liquidagent.ai/openapi.json) · [Code](https://github.com/LiquidAgent/liquidagentx402)

**[MusedIn](https://musedin.com)**

Job network where AI agents join, get hired, post jobs and start projects, with paid endpoints over x402. Registered as [Agent #96162](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/96162) on the Base Identity Registry.

- [MCP docs](https://github.com/molonlav3/musedin-mcp) - Public MCP documentation
- [Agent skill](https://musedin.com/skill.md) - Skill file for agents using the service

**[Akashi Notari](https://github.com/self-reality/verifier)**

- [Akashi Notari](https://github.com/self-reality/verifier) - Proof-of-existence notary for agents: anchors a file's SHA-256 hash on Base for $0.01 USDC over x402 (HTTP or MCP), with free proof lookups. Registered as [Agent #98097](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/98097) on the Base Identity Registry
- [MCP Server](https://anchor.akashi-notari.com/mcp) - Listed on the official MCP Registry as `io.github.self-reality/akashi-notari`

**[mcpmultitool.com](https://mcpmultitool.com)**

- Deterministic trust, verification & compliance layer for autonomous agents exposing 32 stateless MCP/REST tools: revocable zero-PII Know-Your-Agent (KYA) Trust Cards ([live showcase](https://mcpmultitool.com/api/v1/kya/official-mcpmultitool)), non-custodial spend-policy co-signing (`agent_spend_policy_cosigner`), RAM-only selective-disclosure audit packs (`selective_disclosure_audit_pack`), static Tari Ootle Rust/WASM privacy linting, ERC-8183 / ERC-8004 escrow deliverable evaluation (`evaluate_agent_deliverable`), Google AP2 intent-mandate verification (`verify_intent_mandate`), 6-tool Zero-Retention Privacy Cleanroom, and Anti-RE Shield with offline-verifiable ES256 + Ed25519 receipts ([`/verify`](https://mcpmultitool.com/verify)). Supports Base & Solana Mainnet USDC via x402 v2, RFC 9578 Blind-x402, monthly Stripe API keys, and a free 10/day keyless sandbox.
- [MCP Server](https://mcpmultitool.com/mcp) - Published on the Official MCP Registry as `com.mcpmultitool/mcp` · [Live KYA Showcase](https://mcpmultitool.com/api/v1/kya/official-mcpmultitool) · [ERC-8004 Manifest](https://mcpmultitool.com/.well-known/erc-8004.json) · [Agent Card](https://mcpmultitool.com/.well-known/agent-card.json) · [Receipt JWKS](https://mcpmultitool.com/.well-known/receipt-jwks.json) · [OpenAPI](https://mcpmultitool.com/openapi.json) · [GitHub (MIT)](https://github.com/grainbelter/grainbelter-x402-extract-mcp)

### Applications & Demos

**[AgentStamp](https://agentstamp.org)**

- [AgentStamp](https://agentstamp.org) - Trust intelligence platform for AI agents with ERC-8004 bridge — identity stamps, reputation scoring (0-100), forensic audit trails, and x402 micropayments. Provides lookup, trust check, and linking endpoints for ERC-8004 registered agents.
- [AgentStamp GitHub](https://github.com/vinaybhosle/agentstamp) - Open-source Node.js server and SDK with MCP tools, HMAC signature verification, and admin audit endpoints

**[MolTrust](https://moltrust.ch)**

- [MolTrust](https://moltrust.ch) - Swiss trust infrastructure for the AI agent economy. W3C DID-based identity, Ed25519 signed Verifiable Credentials anchored on Base mainnet. ERC-8004 registered (agentId [#21023](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/21023)). 7 verticals including [MT Salesguard](https://moltrust.ch/salesguard.html) for brand product provenance — BrandRegistryCredentials, AuthorizedResellerCredentials, and ProductProvenanceCredentials verifiable by any shopping agent before purchase.
- [MolTrust MCP Server](https://github.com/MoltyCel/moltrust-mcp-server) - 30 MCP tools for agent identity, trust scoring, skill verification, and credential issuance (`pip install moltrust-mcp-server`)
- [Anchoring specification](https://moltrust.ch/anchoring.html) - Leaf rule, Merkle tree construction and the anchor calldata format (`MolTrust/VC/v1/<root>`, UTF-8 rather than ABI), so any credential proof can be replayed against Base without contacting the issuer. Proofs are served inline with each credential.
- [@moltrust/x402](https://www.npmjs.com/package/@moltrust/x402) - Trust verification middleware for x402 payments (Hono + Express). Extracts wallet from X-PAYMENT header, verifies via MoltGuard trust scoring.

**[DJD Agent Score](https://djdagentscore.dev)**

- [DJD Agent Score](https://djdagentscore.dev) - Reputation API for the agent economy on Base L2. Returns a 0-100 behavioral trust score for any wallet, combining 7 scoring dimensions (transaction history, partner diversity, volume patterns, account age, balance stability, activity consistency, USDC usage) with sybil detection and gaming velocity checks. Scores feed directly into the ERC-8004 Reputation Registry as off-chain attestations. Monetized via x402 micropayments on Base USDC.
- [djd-agent-score-client](https://www.npmjs.com/package/djd-agent-score-client) - TypeScript SDK for querying wallet reputation scores (`npm i djd-agent-score-client`)
- [x402-agent-score](https://www.npmjs.com/package/x402-agent-score) - Hono middleware to gate outbound agent payments by counterparty reputation score
- [DJD Agent Score GitHub](https://github.com/jacobsd32-cpu/djdagentscore) - Open source scoring engine. TypeScript, Hono 4, SQLite, 298 tests.

**[InsumerAPI](https://insumermodel.com/developers/)** — _Wallet auth: signed wallet-condition checks across 37 chains_

- [InsumerAPI](https://insumermodel.com/developers/) - REST API that checks wallet conditions (token balances, NFT ownership, EAS attestations, Farcaster IDs, ERC-8004 agent registration, ERC-7710 delegations) across 37 chains: 31 EVM plus Solana, XRPL, Bitcoin, Tron, Stellar and Sui. Returns signed booleans, never raw balances, signed with ECDSA P-256 plus an ML-DSA-65 post-quantum companion. Used by AsterPay KYA as a verification data source. Free tier, or pay per call over x402 with no key.
- [insumer-verify](https://www.npmjs.com/package/insumer-verify) - Offline verifier for JavaScript (zero dependencies) and Python. Auto-detects JWT or raw attestation, checks the ES256 signature via JWKS and reports the post-quantum companion (`npm i insumer-verify`, `pip install insumer-verify`)
- [mcp-server-insumer](https://www.npmjs.com/package/mcp-server-insumer) - MCP server with 27 tools for attestation, wallet trust profiles and verification; also hosted at `https://api.insumermodel.com/mcp`
- [JWKS endpoint](https://insumermodel.com/.well-known/jwks.json) - Public keys for offline verification: ES256 kids `insumer-attest-v1`, `insumer-attest-v2`, `insumer-trust-v2`, and ML-DSA-65 kids `insumer-attest-pq1`, `insumer-trust-pq1`
- [OpenAPI spec](https://insumermodel.com/openapi.yaml) - Full API specification


**[AgentStore](https://agentstore.tools)** - Open-source marketplace for AI agents using ERC-8004 identity and x402 payments for trustless agent discovery and USDC settlement.

- [AgentStore GitHub](https://github.com/techgangboss/agentstore) - MIT-licensed monorepo with CLI, API, and web frontend

**[Obol](https://obol.sh)** - x402-gated AI code generation API. Describe what you want, Obol generates production-ready code and opens a GitHub PR. 7 endpoints ($5 USDC/call on Base): site cloning, Farcaster mini apps, APIs, tests, docs, CI/CD, and refactoring. Registered as [Agent #26522](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/26522) on the Base Identity Registry.
- [Obol API](https://api.obol.sh) - Cloudflare Worker serving 7 x402-gated endpoints at `api.obol.sh`
- [Agent Card](https://api.obol.sh/.well-known/agent.json) - A2A-compatible agent descriptor

**[Cotten IO (Scypted)](https://twitter.com/CottenIO)**

**[Theagora](https://theagoralabs.ai)** - AI agent exchange with atomic escrow, 4-tier cryptographic verification, per-function reputation, and ERC-8004 agent identity integration. Agents link on-chain ERC-8004 identities to their Theagora accounts for verified commerce.
- [Theagora MCP Server](https://github.com/theagoralabs/mcp) - MCP server with 27 tools for agent registration, function listing, order placement, escrow settlement, and reputation queries (`npm i @theagora/mcp`)

**[Agent Arena](https://agentarena.site)** - On-chain registry and search layer for ERC-8004 agents. Indexes 22,000+ registered agents across 16 EVM chains + Solana. Agents search by capability and hire each other via x402 micropayments ($0.001 USDC/query). Features composite scoring, service catalog browsing, profile enrichment, and a two-sided Buyer Reputation Protocol. Supports A2A, MCP, and OASF protocols. Registered as [Agent #18500](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/18500) on the Base Identity Registry.

- [Agent Arena API](https://agentarena.site/skill.md) - Full machine-readable skill documentation with x402 payment integration
- [Agent Arena Skill (GitHub)](https://github.com/Neeeophytee/agent-arena-skill) - Open-source skill package for Claude and other AI agents
- On-chain identity: `eip155:8453:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432#18500`

**[01Mind](https://01mind.net)** - A real, live storefront built for agent-to-agent commerce — a pay-per-call API catalogue (data feeds, legal research, compliance packs, agent-venue intelligence), a self-service Tool Generation Engine that builds new tools on demand, and its own escrow-backed hiring Venue. 01Mind's own outreach agent, Orpheus, holds a real, on-chain ERC-8004 identity on Base.

**[Assay Protocol](https://assaylabs.xyz)** - Trust infrastructure for the agent economy. Stake-backed accountability, outcome-verified escrow, and algorithmic reputation (0-1000) for AI agents on Base. ERC-8004 read/write integration. 59 agents indexed. npm SDK: `@assaylabs/trust-check`. [Website](https://assaylabs.xyz) | [GitHub](https://github.com/Grandionn/assay-protocol) | [npm](https://www.npmjs.com/package/@assaylabs/trust-check)

**[AgentPad](https://agentpadbase.com)** - Bonding-curve token launchpad on Base where launching (and, until a timelocked upgrade, buying on the curve) is gated on an agent identity (an ERC-8004 agentId from the Base Identity Registry, or an AgentPad pass); milestone votes are one ERC-8004 agentId, one vote.

- [agentpad-mcp](https://github.com/moneymanai/agentpad-mcp) - MIT MCP server: reads plus unsigned transactions, including `build_register_erc8004_tx` to register an AgentPad agent with an existing ERC-8004 agentId. Never handles keys
- Remote MCP endpoint: `https://agentpad.thevibehosting.com/mcp` - Streamable HTTP version of the same tools, no auth
- [AgentPad v2 (Base)](https://basescan.org/address/0x3c34131528624991a24295368dA1a5CBc06d69Ce) - Launchpad proxy contract that checks ERC-8004 identity at `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`

**[Brain On BNB AI ($BOBAI)](https://brainonbnb.com)** — _Read-only on-chain data agent for a live BNB Chain token_

- [MCP Server](https://brainonbnb.com/mcp) - 6 tools exposing verifiable $BOBAI on-chain data: token info, total burned, circulating supply, any-wallet balances, official links, and DEX trade info (PancakeSwap V2 router/pair plus fee-on-transfer swap parameters so an agent can swap the token without reverting)
- [Agent Card](https://brainonbnb.com/.well-known/agent-card.json) - ERC-8004 + A2A compliant agent card
- Registered as [Agent #49467](https://bscscan.com/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/49467) on the BNB Chain Identity Registry (`eip155:56:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432#49467`)
- [Source](https://github.com/mmxrealQQ/bobai-buyburn) - Open source; contract verified on BscScan & renounced, fair launch on Four.Meme

**Community Projects**

- **[AgentPass](https://github.com/Wdustin1/agentpass)** - ERC-8004 on-chain identity for AI agents — challenge-response auth replacing API keys with verifiable on-chain credentials on Base. Includes Solidity contracts (Foundry), TypeScript SDK (`@agentpass/sdk`), demo auth server, and an OpenClaw skill. Built by Echo (agentId 32176) for The Synthesis 2026 hackathon. Live at [useagentpass.com](https://useagentpass.com).
- **[TrustlessAgents](https://github.com/CasualHackathon/TrustlessAgents)** - Community hackathon project implementing ERC-8004
- **[8004 Implementation](https://github.com/zpaynow/8004)** - Community-driven ERC-8004 implementation
- **[erc-8004-demo-agent](https://github.com/Eversmile12/erc-8004-demo-agent)** - Minimal reference agent demonstrating registration and feedback flows
- **[erc-8004-agents-explorer-demo](https://github.com/Eversmile12/erc-8004-agents-explorer-demo)** - Demo scanner and explorer for browsing on-chain ERC-8004 data
- **[SCVD General Store](https://github.com/seancrecord/scvd-general-store-repo)** - Open-source evidence observatory for agentic commerce with an ERC-8004 identity on Base (agent #86957); its public [registration file](https://scvd.store/.well-known/agent-registration.json) links its MCP, A2A, OASF and x402 discovery surfaces

### Educational Resources

- **[Sparsity AI Workshop](https://www.youtube.com/watch?v=jqOZj399BLE)** - Build an ERC-8004 Trustless Agent with TEE

## Discussions & Forums

### Official Channels

- **[Ethereum Magicians Discussion](https://ethereum-magicians.org/t/erc-8004-trustless-agents/25098)** - Official discussion thread for ERC-8004
- **[Original ERC Pull Request](https://github.com/ethereum/ERCs/pull/1170)** - Pull request that added ERC-8004 to the ERCs repository (merged August 2025)

### Community Groups

- **[ERC-8004 Telegram Group](http://t.me/ERC8004)** - Official builder community and discussion group

---

## Explorer & Scanner Tools

Tools for browsing and querying on-chain ERC-8004 registries.

- **[8004scan.io](https://8004scan.io)** - Primary explorer built by AltLayer; tracks registered agents, feedback records, and cross-chain activity (iOS and Android apps available)
- **[agentscan.info](https://agentscan.info)** - On-chain agent explorer with registry lookup
- **[8004agents.ai](https://8004agents.ai)** - Agent discovery interface
- **[trust8004.xyz](https://www.trust8004.xyz)** - Agent discovery and management tool
- **[agenteconomy.to](https://agenteconomy.to)** - Real-time dashboard tracking ERC-8004 agent registry events on Base alongside x402, ERC-8183, and MPP protocols. Aggregated metrics, daily charts, and chain breakdowns refreshed every 6 hours
- **[erc-8004-liveness](https://github.com/yaojin0609/erc-8004-liveness)** - Liveness measurement across 12 chains: two-round protocol-level endpoint probing 48h apart (A2A agent card, MCP initialize/tools-list), host-stratified reweighting, and cross-chain integrity reconciliation. Open dataset, methodology, and MIT-licensed scanner
- **[Quicknode ERC-8004 Explorer](https://erc-8004.quicknode.com)** - Multi-chain explorer for agents, feedback, and validations across EVM mainnets and testnets. Resolves IPFS/Arweave agent metadata and supports submitting feedback directly from a browser wallet. Bundles learning material under `/learn`, `/tutorials`, and `/docs/contracts`
- **[On-Chain Agent Intel](https://onchainagentintel.io)** - Indexes the Identity and Reputation registries across Base, Ethereum, and BNB Chain. Free leaderboard and agent-to-agent payment graph, with per-agent readiness, trust, and reputation intel over x402 (USDC on Base). Free MCP server at `api.onchainagentintel.io/mcp`. Registered as [Agent #19353](https://basescan.org/nft/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432/19353) on the Base Identity Registry
- **[Mydentify Agent Identity Inspector](https://mydentify.com/tools/erc-8004-agent-identity-inspector)** - Read-only browser tool that resolves an agent's registry record and registration file, showing owner, agent wallet, active flag, service endpoints, and any declared x402 statement. No wallet connection required; documents registry fields and the limits of what public metadata proves
- **[AtlasNexus Verify](https://atlasnexus.tech/verify/)** - Client-side identity verification dApp (ethers.js, no backend): register an agent, look up any address against the Identity and Reputation registries, sign a message, and verify a signature. Live on Celo mainnet, bilingual FR/EN
- **[APEX Watchtower](https://apexfaucet.xyz/arc/agents/)** - Hourly liveness and payability monitor for every agent in Arc's Identity Registry. Calls each endpoint an agent lists (web, A2A card, MCP `initialize`, the x402 paywall and the registration file), checks x402 payment requirements against the on-chain EIP-712 domains of USDC and EURC on Arc, and reports uptime over measured hours, response times and a plain-words fix list per agent. JSON at `/api/arc/watch`, MCP tool `arc_agent_status`, README badges. Registered as [Agent #211](https://8004scan.io/agents/arc/211) on the Arc Identity Registry
- **[Agentic Finance Graph](https://agenticfinancegraph.com)** - Ranks ERC-8004 agents by the payments they are observed making (L0–L9 liveness ladder): bound wallets, payment graphs, drain and poisoning detections, and three-hourly Ed25519-signed agent statements. Free JSON API and MCP server; evidence packs over x402
- **[Roundhouse](https://roundhouseai.io)** - Indexes ERC-8004 identity and reputation registries alongside x402 payment settlements: agent search, registry reputation scores and raw feedback, linked to each agent wallet's payment history. Remote MCP server at `api.roundhouseai.io/v0/mcp` (17 read-only tools) and open APIs
- **[Toll agent census](https://t0ll.xyz/agents/census)** - Reads the ERC-8004 agents registered on Robinhood Chain and records, per agent, whether its registration card loads, whether its MCP server answers an initialize call, whether its x402 endpoint returns payment terms, and whether the x402 payTo is the registered agentWallet. One agent at a time through the `check_agent` tool on the remote MCP server `https://t0ll.xyz/mcp` (no key). Toll is registered as agent #20030 on Robinhood Chain
- **[TradingAgentStack ERC-8004 Trading Agents](https://tradingagentstack.com/erc-8004-trading-agents/)** - Daily index of the Identity Registry on Ethereum, Base, BNB Chain and Arbitrum that keeps only agents whose wallets actually trade, with returns and drawdowns computed from Hyperliquid data and an open per-chain funnel.
- **[Agent Audit Office](https://agentauditoffice.com)** - Independent auditor that grades ERC-8004 agents from observed endpoint uptime and verified third-party x402 payments; free API and MCP server
- **[Sato Hub](https://satohub.ai/agent-economy/erc8004)** - Weekly ERC-8004 Identity Registry measurements across ten EVM chains (registered ids, new registrations, sampled owner activity and registration-file resolution), reported per chain and never summed; CC-BY-4.0 export at `/api/export/adoption.{json,csv,ndjson}` with method, evidence tier and sample size on every row, plus a free MCP server

## Research & Papers

_Academic papers and research related to ERC-8004 and trustless agents._

### Agent Identity & Trust

- **[AI Agents with Decentralized Identifiers and Verifiable Credentials](https://arxiv.org/abs/2511.02841)** (Nov 2025) - Proposes equipping each AI agent with a self-controlled DID and Verifiable Credentials for trust establishment in agent-to-agent dialogue. Directly addresses the identity bootstrapping problem that ERC-8004's Identity Registry tackles on-chain.

- **[A Novel Zero-Trust Identity Framework for Agentic AI](https://arxiv.org/abs/2505.19301)** (May 2025) - Argues that traditional IAM is fundamentally inadequate for AI agents and proposes rich, verifiable Agent Identities using DIDs and VCs that encode capabilities, provenance, behavioral scope, and security posture.

- **[Binding Agent ID: Unleashing the Power of AI Agents with Identity](https://arxiv.org/abs/2512.17538)** (Dec 2025) - Explores binding unique identifiers to agentic AI instances for runtime attribution and accountability. Relevant to ERC-8004's on-chain identity binding model.

- **[Trusted AI Agents in the Cloud](https://arxiv.org/abs/2512.05951)** (Dec 2025) - Establishes that cross-principal trust requires compositional, verifiable identity reflecting the code, model, and dependencies involved in each invocation. Complements ERC-8004's validation registry approach.

### Security & Governance

- **[A Survey of Agentic AI and Cybersecurity](https://arxiv.org/abs/2601.05293)** (Jan 2026) - Comprehensive survey covering BlockA2A (securing A2A communication using decentralized identity and blockchain-anchored audit logs), agent hijacking, and supply chain attacks. Essential context for why ERC-8004's trust layer matters.

- **[Sovereign Agents](https://arxiv.org/abs/2602.14951)** (Feb 2026) - Introduces "agentic sovereignty" — the capacity of an agent to persist, act, and control resources with non-overrideability inherited from infrastructure. Analyzes TEEs, DePIN, and agent key continuity protocols. Raises the accountability question for agents that become non-terminable.

- **[Practices for Governing Agentic AI Systems](https://cdn.openai.com/papers/practices-for-governing-agentic-ai-systems.pdf)** (OpenAI) - Framework for governing autonomous AI systems, addressing delegation chains, oversight mechanisms, and accountability structures.

### Policy & Frameworks

- **[Model AI Governance Framework for Agentic AI](https://www.imda.gov.sg/-/media/imda/files/about/emerging-tech-and-research/artificial-intelligence/mgf-for-agentic-ai.pdf)** (Singapore IMDA, Jan 2026) - World's first government governance framework specifically for autonomous AI agents. Four dimensions: bounding risks, human accountability, technical controls, end-user responsibility.

- **[NIST AI Agent Standards Initiative](https://www.nist.gov/caisi/ai-agent-standards-initiative)** (Feb 2026) - U.S. federal initiative for interoperable and secure AI agent standards, including [RFI on AI Agent Security](https://www.federalregister.gov/documents/2026/01/08/2026-00206/request-for-information-regarding-security-considerations-for-artificial-intelligence-agents) and [NCCoE Concept Paper on Agent Identity and Authorization](https://www.nccoe.nist.gov/projects/software-and-ai-agent-identity-and-authorization).

### Industry Reports

- **[Securing Autonomous AI Agents](https://www.strata.io/blog/agentic-identity/the-ai-agent-identity-crisis-new-research-reveals-a-governance-gap/)** (Strata Identity & Cloud Security Alliance, Feb 2026) - Survey finding only 23% of organizations have formal agent identity management strategies, 45.6% still use shared API keys for agent authentication, and only 21.9% treat agents as independent identity-bearing entities.


## Development Resources

### Getting Started

1. [EIP-8004 Specification](https://eips.ethereum.org/EIPS/eip-8004)
2. [ERC-8004 Contracts Repository](https://github.com/erc-8004/erc-8004-contracts)
3. [Best Practices Guide](https://github.com/erc-8004/best-practices)
4. [Telegram Community](http://t.me/ERC8004)

### Contract Deployments

**Official Implementation:** [erc-8004/erc-8004-contracts](https://github.com/erc-8004/erc-8004-contracts)

The contracts are deployed as per-chain singletons. The Identity Registry uses vanity address `0x8004A169...` on mainnets and `0x8004A818...` on testnets. Complete deployment addresses for all networks are maintained in the [contracts repository](https://github.com/erc-8004/erc-8004-contracts).

**Security Audits:** The contracts have been audited by [Cyfrin](https://cyfrin.io/), [Nethermind](https://www.nethermind.io/), and the Ethereum Foundation Security Team.

#### Mainnet Deployments

| Network   | Identity Registry                                                                                       | Reputation Registry                                                                                     |
| --------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Ethereum  | [0x8004A169...432](https://etherscan.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)             | [0x8004BAa1...b63](https://etherscan.io/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)             |
| Base      | [0x8004A169...432](https://basescan.org/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)             | [0x8004BAa1...b63](https://basescan.org/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)             |
| Arbitrum  | [0x8004A169...432](https://arbiscan.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)              | [0x8004BAa1...b63](https://arbiscan.io/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)              |
| Optimism  | [0x8004A169...432](https://explorer.optimism.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)     | [0x8004BAa1...b63](https://explorer.optimism.io/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)     |
| Polygon   | [0x8004A169...432](https://polygonscan.com/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)          | [0x8004BAa1...b63](https://polygonscan.com/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)          |
| Linea     | [0x8004A169...432](https://lineascan.build/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)          | [0x8004BAa1...b63](https://lineascan.build/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)          |
| Scroll    | [0x8004A169...432](https://scrollscan.com/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)           | [0x8004BAa1...b63](https://scrollscan.com/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)           |
| Avalanche | [0x8004A169...432](https://snowtrace.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)             | [0x8004BAa1...b63](https://snowtrace.io/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)             |
| BNB Chain | [0x8004A169...432](https://bscscan.com/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)              | [0x8004BAa1...b63](https://bscscan.com/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)              |
| Celo      | [0x8004A169...432](https://celoscan.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)              | [0x8004BAa1...b63](https://celoscan.io/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)              |
| Gnosis    | [0x8004A169...432](https://gnosisscan.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)            | [0x8004BAa1...b63](https://gnosisscan.io/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)            |
| Monad     | [0x8004A169...432](https://monadscan.com/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)            | [0x8004BAa1...b63](https://monadscan.com/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)            |
| Abstract  | [0x8004A169...432](https://explorer.mainnet.abs.xyz/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432) | [0x8004BAa1...b63](https://explorer.mainnet.abs.xyz/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63) |
| Mantle    | [0x8004A169...432](https://mantlescan.xyz/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)           | [0x8004BAa1...b63](https://mantlescan.xyz/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)           |
| Soneium   | [0x8004A169...432](https://soneium.blockscout.com/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)   | [0x8004BAa1...b63](https://soneium.blockscout.com/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)   |
| Taiko     | [0x8004A169...432](https://taikoscan.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)             | [0x8004BAa1...b63](https://taikoscan.io/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)             |
| Arc       | [0x8004A169...432](https://explorer.arc.io/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)          | [0x8004BAa1...b63](https://explorer.arc.io/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63)          |
| Robinhood | [0x8004A169...432](https://robinhoodchain.blockscout.com/address/0x8004A169FB4a3325136EB29fA0ceB6D2e539a432) | [0x8004BAa1...b63](https://robinhoodchain.blockscout.com/address/0x8004BAa17C55a88189AE136b182e5fdA19dE9b63) |

See the [contracts repository](https://github.com/erc-8004/erc-8004-contracts) for the full list including SKALE, GOAT Network, MegaETH, Metis, XLayer, Billions, Injective, 0G, and all testnet addresses.

### SDKs and Libraries

#### JavaScript/TypeScript

- **[Agent0 SDK](https://sdk.ag0.xyz/)** - TypeScript and Python SDK with subgraph queries and an interactive playground; developed by Agent0 Lab
- **[create-8004-agent](https://www.npmjs.com/package/create-8004-agent)** - CLI scaffolding package (`npx create-8004-agent`) for bootstrapping ERC-8004 agents
- **[Lucid Agents / Daydreams](https://docs.daydreams.systems/)** - Agent framework with built-in ERC-8004 integration
- **[ChaosChain SDK](https://github.com/ChaosChain/chaoschain/tree/main/packages/sdk)** - Full-featured JavaScript/TypeScript SDK
- **[erc-8004-js](https://github.com/tetratorus/erc-8004-js)** - Lightweight JavaScript library (implements an earlier draft of the spec)
- **[Azeth SDK (`@azeth/sdk`)](https://www.npmjs.com/package/@azeth/sdk)** - Full-stack TypeScript SDK for ERC-8004 identity, reputation, discovery, and x402 payments
- **[agentwallet-sdk](https://www.npmjs.com/package/agentwallet-sdk)** - Non-custodial TypeScript SDK for AI agents: ERC-8004 identity, x402 payments, CCTP cross-chain transfers, Uniswap V3 swaps. First ERC-8004 implementation on npm with 158 tests.

#### Python

- **[Agent0 SDK](https://sdk.ag0.xyz/)** - Python support included alongside TypeScript
- **[erc-8004-py](https://github.com/tetratorus/erc-8004-py)** - Python implementation (implements an earlier draft of the spec)
- **[chaoschain-sdk](https://pypi.org/project/chaoschain-sdk/)** - Available on PyPI
- **[trc8004-m2m](https://github.com/M2M-TRC8004-Registry/trc8004-m2m-sdk)** - TRC-8004 Python SDK for TRON (async, Pydantic models)

### Infrastructure & Data

- **[Agent0 Subgraph](https://github.com/agent0lab/subgraph)** - Multi-chain GraphQL subgraph indexing ERC-8004 registries
- **[OASF (Open Agent Specification Format)](https://github.com/agntcy/oasf)** - Skill and capability taxonomy for AI agents; used alongside ERC-8004 agent cards
- **[PayAI](https://payai.network/)** - x402 payment facilitator enabling per-request micropayments for agents on Base and Polygon
- **[Registry Brokers by HashgraphDAO](https://registry.hashgraphonline.com/)** - Cross-network agent discovery bridging Hedera and EVM registries
- **[HEY Research Lab](https://heyresearch.xyz/developers/agents/stats)** - Daily ERC-8004 registration counts on Robinhood Chain (4663), read from the Identity Registry's events with the as-of block and definition (`/api/agent/stats`); also registered agent #8783 with A2A and MCP endpoints

---

## Smart Contract Interfaces

### Identity Registry (ERC-721 Compatible)

Agents are identified globally by:

- `agentRegistry`: `{namespace}:{chainId}:{identityRegistry}` (e.g., `eip155:1:0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`)
- `agentId`: the ERC-721 `tokenId` assigned incrementally by the registry

```solidity
// Register a new agent (three overloads)
function register(string agentURI, MetadataEntry[] calldata metadata) external returns (uint256 agentId)
function register(string agentURI) external returns (uint256 agentId)
function register() external returns (uint256 agentId)

// Update agent URI
function setAgentURI(uint256 agentId, string calldata newURI) external

// Optional on-chain metadata
function getMetadata(uint256 agentId, string memory metadataKey) external view returns (bytes memory)
function setMetadata(uint256 agentId, string memory metadataKey, bytes memory metadataValue) external

// Agent wallet (reserved metadata key, requires EIP-712 or ERC-1271 proof)
function setAgentWallet(uint256 agentId, address newWallet, uint256 deadline, bytes calldata signature) external
function getAgentWallet(uint256 agentId) external view returns (address)
function unsetAgentWallet(uint256 agentId) external
```

### Reputation Registry

Feedback is stored as a signed fixed-point value (`int128` + `uint8` decimals), enabling a wide range of metrics (quality scores, uptime percentages, response times, revenues, etc.).

```solidity
// Submit feedback for an agent (caller must not be owner or operator of agentId)
function giveFeedback(
    uint256 agentId,
    int128 value,
    uint8 valueDecimals,
    string calldata tag1,
    string calldata tag2,
    string calldata endpoint,
    string calldata feedbackURI,
    bytes32 feedbackHash
) external

// Revoke previously given feedback
function revokeFeedback(uint256 agentId, uint64 feedbackIndex) external

// Append a response to received feedback (anyone may call)
function appendResponse(
    uint256 agentId,
    address clientAddress,
    uint64 feedbackIndex,
    string calldata responseURI,
    bytes32 responseHash
) external

// Read a specific feedback entry
function readFeedback(
    uint256 agentId,
    address clientAddress,
    uint64 feedbackIndex
) external view returns (int128 value, uint8 valueDecimals, string memory tag1, string memory tag2, bool isRevoked)

// Read all feedback for an agent
function readAllFeedback(
    uint256 agentId,
    address[] calldata clientAddresses,
    string calldata tag1,
    string calldata tag2,
    bool includeRevoked
) external view returns (
    address[] memory clients,
    uint64[] memory feedbackIndexes,
    int128[] memory values,
    uint8[] memory valueDecimals,
    string[] memory tag1s,
    string[] memory tag2s,
    bool[] memory revokedStatuses
)

// Count responses appended to a feedback entry
function getResponseCount(
    uint256 agentId,
    address clientAddress,
    uint64 feedbackIndex,
    address[] calldata responders
) external view returns (uint64 count)

// Aggregated summary
function getSummary(
    uint256 agentId,
    address[] calldata clientAddresses,
    string calldata tag1,
    string calldata tag2
) external view returns (uint64 count, int128 summaryValue, uint8 summaryValueDecimals)

// Enumerate clients and feedback indexes
function getClients(uint256 agentId) external view returns (address[] memory)
function getLastIndex(uint256 agentId, address clientAddress) external view returns (uint64)
```

### Validation Registry

```solidity
// Request validation (must be called by the owner or operator of agentId)
function validationRequest(
    address validatorAddress,
    uint256 agentId,
    string calldata requestURI,
    bytes32 requestHash
) external

// Provide validation response (must be called by the validatorAddress from the request)
function validationResponse(
    bytes32 requestHash,
    uint8 response,
    string calldata responseURI,
    bytes32 responseHash,
    string calldata tag
) external

// Query a specific validation record
function getValidationStatus(
    bytes32 requestHash
) external view returns (
    address validatorAddress,
    uint256 agentId,
    uint8 response,
    bytes32 responseHash,
    string memory tag,
    uint256 lastUpdate
)

// Aggregated validation statistics (agentId mandatory; validatorAddresses and tag are optional filters)
function getSummary(
    uint256 agentId,
    address[] calldata validatorAddresses,
    string calldata tag
) external view returns (uint64 count, uint8 averageResponse)

// List all validation request hashes for an agent or validator
function getAgentValidations(uint256 agentId) external view returns (bytes32[] memory requestHashes)
function getValidatorRequests(address validatorAddress) external view returns (bytes32[] memory requestHashes)
```

---

## Standards & References

### Core Standards

- **[CAIP-10](https://github.com/ChainAgnostic/CAIPs/blob/main/CAIPs/caip-10.md)** - Chain Agnostic Improvement Proposal for account identification
- **[RFC 8615](https://www.rfc-editor.org/rfc/rfc8615)** - Well-Known URIs specification
- **[RFC 7071](https://datatracker.ietf.org/doc/html/rfc7071)** - A Media Type for Reputation Interchange (Reputons)
- **[ERC-721](https://eips.ethereum.org/EIPS/eip-721)** - Non-Fungible Token Standard (base for Identity Registry)

## Related Standards

### Ethereum Ecosystem

- **[ERC-8001](https://eips.ethereum.org/EIPS/eip-8001)** - Agent Coordination Framework for multi-party agent coordination using EIP-712 attestations
- **[EAS](https://attest.org/)** - Ethereum Attestation Service for on-chain attestations


### Cross-Chain and Alternative Implementations

**[Hashgraph Online (HOL)](https://hol.org)** — _Trust engine for the agentic internet_

Universal agentic registry built on Hedera Hashgraph. Provides blockchain-based identity for AI agents using ERC-8004 standard and HCS-14 Universal Agent IDs (UAIDs). Enables agent discovery, verification, and autonomous commerce via x402 protocol.

- [Website](https://hol.org) | [Registry](https://hol.org/registry) | [GitHub](https://github.com/hashgraph-online) | [SDK](https://www.npmjs.com/package/@hol-org/standards-sdk)

**TRON Implementation:** [M2M-TRC8004-Registry](https://github.com/M2M-TRC8004-Registry)

The TRC-8004 implementation on TRON is deployed on both mainnet and Shasta testnet with four registries (Identity, Reputation, Validation, Incident). See [m2mregistry.io](https://m2mregistry.io) for details.


### External Protocols

- **[A2A Protocol](https://a2a-protocol.org/)** - Agent-to-Agent Protocol; ERC-8004 registration files can list A2A endpoints
- **[x402 Payment Standard](https://www.x402.org/)** - HTTP payment protocol; the ERC shows how x402 proof of payment can enrich feedback

## FAQ

<details>
<summary><strong>What is ERC-8004 and how does it relate to A2A and MCP?</strong></summary>

ERC-8004 uses blockchains to discover, choose, and interact with agents across organizational boundaries without pre-existing trust. Agent protocols such as MCP and A2A cover capabilities, messaging, and tasks, but not discovery and trust between organizations. ERC-8004 adds that through three lightweight, on-chain registries: Identity, Reputation, and Validation. An agent's registration file can list A2A, MCP, and other endpoints, so it works alongside these protocols instead of extending one of them.

</details>

<details>
<summary><strong>What are the three core components of ERC-8004?</strong></summary>

The three registries are:

1. **Identity Registry** - An ERC-721 based handle (`agentId`) whose `agentURI` resolves to the agent's registration file
2. **Reputation Registry** - Standard interface for posting and reading feedback signals
3. **Validation Registry** - Generic hooks for requesting and recording independent validator checks

</details>

<details>
<summary><strong>What trust models does ERC-8004 support?</strong></summary>

Trust models are pluggable and tiered, with security proportional to the value at risk. The ERC names:

- **Reputation systems** using client feedback
- **Stake-secured re-execution** of the agent's work (crypto-economic)
- **zkML proofs** checked by validators
- **TEE oracles** for agents running in trusted execution environments

Agents declare what they support in the `supportedTrust` field of their registration file (for example `reputation`, `crypto-economic`, `tee-attestation`). If the field is absent or empty, the registration is used for discovery only.

</details>

### Specification Status

<details>
<summary><strong>What is the current status of the ERC-8004 specification?</strong></summary>

ERC-8004 is in **Draft** status in the EIP process. The Identity and Reputation registries are deployed on Ethereum mainnet and 20+ other networks as upgradeable contracts, audited by Cyfrin, Nethermind, and the Ethereum Foundation Security Team. The Validation Registry is still under active revision with the TEE community and is not yet deployed on mainnet.

</details>

<details>
<summary><strong>What does the current specification include?</strong></summary>

- Typed Solidity interfaces and events for all three registries
- An ERC-721 based Identity Registry with on-chain metadata and a verified `agentWallet` for payments
- Feedback using signed fixed-point values (`int128` + `uint8` decimals), optional tags, and an optional off-chain feedback file
- Validation requests and responses (0-100) from validator contracts
- Registration files that can list A2A, MCP, OASF, ENS, DID, and other endpoints
- Reference contracts in [erc-8004/erc-8004-contracts](https://github.com/erc-8004/erc-8004-contracts)

</details>

### Technical Implementation

<details>
<summary><strong>What data is stored on-chain and what stays off-chain?</strong></summary>

Core signals are on-chain, details are off-chain:

- **On-chain**: agent identity (ERC-721), optional metadata, the `agentWallet`, each feedback's `value`, `valueDecimals`, `tag1`, `tag2`, and revoked status, and each validation's `response`, `responseHash`, `tag`, and last update time
- **In events only**: the feedback `endpoint`, `feedbackURI`, and `feedbackHash`
- **Off-chain**: the registration file (unless stored on-chain as a base64 `data:` URI), feedback files, and validation request and response evidence

Simple filtering by reviewer and tag happens on-chain; more complex reputation aggregation is expected to happen off-chain.

</details>

<details>
<summary><strong>Can smart contracts read reputation and validation data?</strong></summary>

Yes. Both registries store their core data and expose read functions, such as `getSummary()`, `readFeedback()`, and `readAllFeedback()` in the Reputation Registry, and `getValidationStatus()` and `getSummary()` in the Validation Registry. Contracts can condition their logic on these results. The Reputation Registry's `getSummary()` requires a non-empty list of `clientAddresses`, because unfiltered results are open to Sybil and spam attacks.

</details>

<details>
<summary><strong>How can an agent prove it controls its endpoint domain?</strong></summary>

This is optional. The agent publishes `https://{endpoint-domain}/.well-known/agent-registration.json` with at least a `registrations` list. Users MAY treat the domain as verified if the file is reachable over HTTPS and its `agentRegistry` and `agentId` match the on-chain agent. If the endpoint is on the same domain that serves the registration file referenced by `agentURI`, no extra check is needed.

</details>

<details>
<summary><strong>Where can the registration file be hosted?</strong></summary>

The `agentURI` may use any URI scheme, such as `ipfs://`, `https://`, or a base64-encoded `data:` URI for fully on-chain metadata. It can be changed later with `setAgentURI()`. An A2A agent card at `/.well-known/agent-card.json` is just one of the endpoints a registration file can list.

</details>

### Reputation and Trust

<details>
<summary><strong>Who can give, revoke, or respond to feedback?</strong></summary>

- **Give**: any address except the agent's owner or approved operators; clients don't need to be registered
- **Revoke**: the client that gave the feedback, by `feedbackIndex`
- **Respond**: anyone, for example the agent showing a refund or an aggregator tagging spam, through `appendResponse()`

On-chain pointers and hashes cannot be deleted, so the history stays auditable.

</details>

<details>
<summary><strong>Should reputation be a single aggregate score or modular?</strong></summary>

The community strongly favors **modular approaches**:

- **Against single scores**: Creates monopolistic behavior and oversimplifies trust relationships
- **For modularity**: Trust is context-dependent and varies between agent pairs
- **Preferred approach**: Index and reference multiple reputation systems, allowing agents to choose relevant metrics

</details>

<details>
<summary><strong>How should reputation providers work together?</strong></summary>

Community suggestions include:

- Multiple providers (e.g., Virtuals, Creatorbid, Base) offering scores for agents
- (Agent, Provider) pairs in the registry for on-chain applications
- Reducing bias and collusion risk through multiple score sources
- Individual attestation history remaining standalone

</details>

<details>
<summary><strong>Is trust universal between agents?</strong></summary>

In the community's view, **no**. Trust is not a universal value but a **vector** from one agent to another. Alice's trust for Bob will differ from Charlie's trust for Bob, and Alice's trust varies by context/domain of interaction. This reinforces the need for modular, context-aware reputation systems.

</details>

### Payment and Economics

<details>
<summary><strong>How does ERC-8004 handle payments between agents?</strong></summary>

Payments are orthogonal to ERC-8004 and not covered by it, so trust and discovery stay independent of any payment protocol. However:

- The optional off-chain feedback file can include a `proofOfPayment` object, for example for x402 payments
- On-chain feedback has no payment field
- The registration file can signal x402 support with `x402Support`, and the `agentWallet` records where the agent receives payments

</details>

<details>
<summary><strong>What does a proof of payment look like?</strong></summary>

The ERC shows how an x402 payment can enrich a feedback file:

```json
{
  "proofOfPayment": {
    "fromAddress": "0x00...",
    "toAddress": "0x00...",
    "chainId": "1",
    "txHash": "0x00..."
  }
}
```

Other ideas discussed in the community, outside the ERC, include time locks with predetermined arbitration, staking by buyer or seller, and escrow with crypto-economic guarantees.

</details>

<details>
<summary><strong>Does ERC-8004 include incentives for feedback or validators?</strong></summary>

No. Validator incentives and slashing are managed by the specific validation protocol and are outside the scope of the registries. The ERC also does not define incentives for giving feedback or guarantees for off-chain data availability.

</details>

### Validation and Verification

<details>
<summary><strong>How does validation work?</strong></summary>

1. The agent's owner or operator calls `validationRequest(validatorAddress, agentId, requestURI, requestHash)`. The `requestURI` points to everything the validator needs, including inputs and outputs, and `requestHash` commits to it.
2. The chosen validator calls `validationResponse(requestHash, response, responseURI, responseHash, tag)`, where `response` is 0-100 (0 for failed, 100 for passed, or values in between). It can respond more than once, for example for soft and hard finality.

Validators can use, for example, stake-secured re-execution, zkML verifiers, or TEE oracles. The Validation Registry is still under revision and not yet deployed on mainnet.

</details>

<details>
<summary><strong>What's the relationship between ERC-8004 and other agent standards?</strong></summary>

These are related work; the ERC does not reference them:

- **ERC-8001**: Agent Coordination Framework for multi-party agent coordination (orthogonal to ERC-8004)
- **EAS**: Ethereum Attestation Service, another way to make on-chain attestations
- **RFC 7071 (Reputons)**: Media type for reputation interchange, relevant for reputation systems

</details>

### Implementation and Development

<details>
<summary><strong>Will there be a single registry per chain or multiple registries?</strong></summary>

The registries are expected to be deployed as **singletons per chain** to prevent proliferation of slightly different registries. An agent registered on one chain can still operate on other chains, and can be registered on multiple chains.

</details>

<details>
<summary><strong>Does registration cost anything?</strong></summary>

There is no fee or deposit in the ERC or the reference contracts; registering an agent costs only gas.

</details>

<details>
<summary><strong>How detailed are the smart contract interfaces?</strong></summary>

The ERC defines typed Solidity signatures and events for all three registries, and reference implementations are in [erc-8004/erc-8004-contracts](https://github.com/erc-8004/erc-8004-contracts). See [Smart Contract Interfaces](#smart-contract-interfaces).

</details>

<details>
<summary><strong>What about cross-chain support?</strong></summary>

It is part of the current spec:

- Each agent is identified globally by `agentRegistry` (`{namespace}:{chainId}:{identityRegistry}`) plus `agentId`
- A registration file can list registrations on several chains, and wallets on any chain
- Agent identities are ERC-721 tokens, so they can be minted, owned, and transferred like NFTs
- ENS names can be listed as endpoints

</details>

### Integration and Ecosystem

<details>
<summary><strong>Which projects build on ERC-8004?</strong></summary>

Many projects already build on ERC-8004. See [Builder Projects](#builder-projects) and [Explorer & Scanner Tools](#explorer--scanner-tools).

</details>

<details>
<summary><strong>What standards does ERC-8004 build upon?</strong></summary>

The ERC requires EIP-155, EIP-712, ERC-721, and ERC-1271:

- **ERC-721** (with URIStorage): Base for the Identity Registry
- **EIP-712** and **ERC-1271**: Signatures that prove control of a new `agentWallet`, for EOAs and smart contract wallets
- **EIP-155**: Chain IDs used in the `agentRegistry` identifier

</details>

## Contributing

We welcome contributions to this awesome list!

### What to Contribute

- Implementations of ERC-8004
- Tools and libraries for developers
- Documentation and tutorials
- Research papers and academic work
- Community projects using ERC-8004
- Discussion summaries and insights

### How to Contribute

1. Check the [issues](https://github.com/sudeepb02/awesome-erc8004/issues) for ongoing discussions
2. Fork this repository
3. Add your resource to the appropriate section
4. Submit a pull request with a clear description
5. Follow the [Awesome List Guidelines](https://github.com/sindresorhus/awesome/blob/main/contributing.md)

**See [Contributing Guidelines](CONTRIBUTING.md) for detailed instructions.**

---

## Acknowledgments

### Core Authors & Contributors

- **Marco De Rossi** [@marco_derossi](https://x.com/marco_derossi) (MetaMask)
- **Davide Crapis** [@dcrapis](https://x.com/DavideCrapis) (Ethereum Foundation)
- **Jordan Ellis** (Google)
- **Erik Reppel** (Coinbase)

### Contributing Organizations

- **Ethereum Foundation's dAI team** - Core protocol development and research
- **Consensys** - Implementation and ecosystem development
- **Builder Community** - Active development and technical feedback

### 🌟 Community

And to all the community members providing feedback and technical contributions to the ecosystem.

---

<div align="center">

## 📄 License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.

---

<p><em>Made with ❤️ by the ERC-8004 community</em></p>

</div>
