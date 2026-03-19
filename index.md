---

layout: col-sidebar
title: OWASP AI Trust Protocol (AITP)
tags: ai-trust agents security protocol attestation
level: 2
type: documentation
pitch: A cryptographic trust architecture for autonomous agent systems. Process integrity, nonrepudiation, and bounded blast radius for AI agents.

---

The AI Trust Protocol (AITP) is a specification for trust, verification, and accountability in autonomous and semi-autonomous agent systems. It defines six cryptographic trust primitives, three operational tiers, a scalable verification architecture (DDA), and resilience requirements for hybrid deployment.

AITP does not guarantee output correctness. It guarantees that every agent action is attributed, signed, scoped, and auditable. Due process for AI.

## Documents

| Document | Description |
|----------|-------------|
| [AITP Specification](https://github.com/OSInfo-inc/aitp/blob/main/spec/AITP-Specification.md) | Full technical specification (Sections 1-10) |
| [AITP Top 10 Agent Trust Risks](https://github.com/OSInfo-inc/aitp/blob/main/spec/AITP-Top-10.md) | Ten critical trust risks in agentic AI systems |
| [AITP / OWASP Agentic Top 10 Crosswalk](https://github.com/OSInfo-inc/aitp/blob/main/spec/AITP-Agentic-Top10-Crosswalk.md) | Mapping of OWASP Agentic Application risks to AITP mitigations |

## Core Concepts

### Six Trust Primitives

- **Agent Identity.** Ed25519 key pairs bound to agent instances. Cryptographic identity, not nominal.
- **Scope Binding.** Explicit permission manifests (read, process, write, execute, delete). No ambient authority.
- **Attestation.** Signed, hash-chained, append-only records of every agent action.
- **Co-signature Protocol.** Two-person integrity for consequential actions. No single point of compromise.
- **Signing Authority.** Stateless, deterministic policy engine. No LLM. Immune to prompt injection.
- **Revocation.** Immediate key revocation, action freeze, and blast radius containment.

### Three Operational Tiers

- **Tier 1: Observe.** Read-only. Output to quarantine buffer only.
- **Tier 2: Process.** Analyze quarantined content. Cross-architecture review. No external effect.
- **Tier 3: Act.** Real-world execution. Co-signature required. Graduated by consequence.

### Distributed Deterministic Attestation (DDA)

A five-tier verification pyramid that reduces millions of items to single-digit human decision points through distributed, cross-architecture validation with cryptographic attestation at every tier.

## Why AITP

Every major agent framework deployed today operates on implicit trust. There is no standard for verifying that an autonomous agent acted correctly, within scope, and without compromise. AITP is the only architecture that assumes breach rather than designing solely for prevention.

## Getting Involved

AITP is an incubator-stage project. Contributions, review, and red-teaming are welcome.

- [GitHub Repository](https://github.com/OSInfo-inc/aitp)
- [Submit Issues](https://github.com/OSInfo-inc/aitp/issues)

## Related OWASP Projects

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/)
- [OWASP AI Security and Privacy Guide](https://owasp.org/www-project-ai-security-and-privacy-guide/)
