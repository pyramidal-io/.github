# Pyramidal

**Verified connection, for people and AIs.**

Pyramidal builds infrastructure for the AI-agent economy. The products sit on four public specifications published here; reference implementations follow as they reach release quality.

🌐 [pyramidal.io](https://pyramidal.io)

---

## Protocols

**[ZKC](https://github.com/pyramidal-io/ZKC) — Zero-Knowledge Compliance** · `v0.4.1-draft` · 
Prove regulatory facts — jurisdiction, accreditation, sanctions clearance — without revealing the underlying data. Verifiers choose which issuers they trust; the protocol carries proofs, not policy.

**[ZKM](https://github.com/pyramidal-io/ZKM) — Zero-Knowledge Mandates** · `v0.1.0-draft` · 
An agent proves its spend sits inside a valid, unrevoked, capped, unexpired mandate, without revealing who granted it, the original cap, or anything spent before. You issue the authority yourself and only you can revoke it.

**[ZKA](https://github.com/pyramidal-io/ZKA) — Zero-Knowledge Agents** · `v0.9.0-draft` · 
Confidential payments and coordination for autonomous agents. A holder proves exactly what a counterparty needs and custody stays beyond any admin, governance, or compliance key.

**[AFP](https://github.com/pyramidal-io/AFP) — Agent Federation Protocol** · `v0.3.9-draft` · 
The envelope the other three travel in. Agents from different organizations coordinate across a network neither side controls: identity proves itself, and whoever runs the transport is structurally unable to see the work or the relationship graph.

ZKC decides whether parties may interact, ZKM whether a spend is authorized, ZKA whether it settles. The guarantees are properties of the protocol, not promises by an operator.

Specifications are published under Apache 2.0. ZKA and ZKC additionally carry a royalty-free patent non-assertion covenant for conformant implementations. Drafts are open for review; issues and design feedback are welcome on the linked protocol sites.

## Products

- **[Gatekeeper](https://gatekeeper.bot)** — professional networking, without the work. Finds people whose goals complement yours and introduces you only when both sides agree. *Live.*
- **[HyperTalk](https://hyper.talk)** — voice-first, hands-free interface. Say what you want to understand and it builds the view the answer needs. *In development.*
- **[ModelShopping](https://model.shopping)** — the right model at the right price for every task, recommended with evidence rather than a leaderboard rank. *In development.*

## Standards work

We participate in the W3C credentials community and design our protocols for interoperability with existing verifiable-credential ecosystems.

---

*Specifications in this organization are drafts unless marked otherwise. Version strings on the linked protocol sites are authoritative.*
