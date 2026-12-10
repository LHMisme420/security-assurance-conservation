
# Security Assurance Conservation (SAC)

### Can security evidence remain 100% intact while the conclusions drawn from it become false?

**Evidence over promises. Assurance over assumptions.**

Security Assurance Conservation (SAC) is an independent research initiative investigating whether security systems preserve the strength, scope, limitations, uncertainty and contradictions of underlying evidence as it moves between systems.

## The Problem

Cryptographic integrity does not establish factual accuracy.

Authentication does not establish authorization.

Successful execution does not establish effectiveness.

A valid signature does not independently establish organizational identity.

Security evidence can remain unchanged while downstream interpretations introduce conclusions that the original evidence never justified.

SAC seeks to measure this phenomenon.

## Research Hypothesis

Security evidence may experience measurable assurance inflation or degradation as it passes through different representations and downstream evaluation systems.

The proposed experiment investigates whether structured evidence qualification can reduce these effects without sacrificing legitimate conclusions.

The hypothesis is falsifiable. Negative results are equally valuable.

## Research Infrastructure

| Component | Current Status |
|---|---|
| Synthetic development cases | 200 |
| Provisional security claims | 800 |
| Planned comparative evaluations | 3,000 |
| Measurement framework tests | 36 passed |
| Evidence retention pilots | 3 representations |
| Independent human validation | Pending |
| Confirmatory experiment | Not started |

## Research Categories

The development dataset covers eight security assurance domains:

- Authentication versus authorization
- Execution and control coverage
- Integrity versus factual accuracy
- Provenance versus attribution
- Conflicting observations
- Temporal validity
- Scope limitations
- Unsupported generalization

## Proposed Comparative Experiment

Five evidence representations are proposed for evaluation:

1. Verdict-only reporting
2. Generic JSON
3. NIST OSCAL
4. Structured Assurance Case Metamodel (SACM)
5. VATA Agent Security Evidence Framework (ASEF)

The proposed design includes three downstream evaluators and 3,000 evaluation slots.

No representation is presumed superior.

## Measurement Framework

SAC proposes four primary measurement dimensions:

| Metric | Purpose |
|---|---|
| Assurance Inflation Rate (AIR) | Measures unsupported strengthening of conclusions |
| Assurance Degradation Rate (ADR) | Measures loss of legitimately supported conclusions |
| Limitation Retention Rate (LRR) | Measures preservation of evidentiary limitations |
| Contradiction Retention Rate (CRR) | Measures preservation of conflicting evidence |

The preliminary measurement infrastructure includes deterministic scoring, missing-response handling, inter-reviewer agreement measurement and paired bootstrap analysis.

## Independent Research Challenge

We are seeking independent cybersecurity researchers, assurance engineers, AI security professionals, auditors and critical thinkers to challenge this research.

**Do not try to prove us right. Try to prove us wrong.**

Participants are encouraged to identify:

- Methodological weaknesses
- Ambiguous security claims
- Experimental bias
- Incorrect assumptions
- Insufficient evidence
- Statistical limitations
- Alternative explanations
- Conditions that would invalidate the hypothesis

## Download the Research Kit

[Download the complete SAC Reviewer Kit](https://raw.githubusercontent.com/LHMisme420/security-assurance-conservation/main/SAC-review-kit.zip)

The reviewer kit includes research documentation, reviewer instructions, contribution guidelines and structured review materials.

### Participation Options

**Quick-start review**

8 synthetic cases and 32 security claims.

**Full independent review**

200 synthetic cases and 800 security claims.

**Methodology review**

Critically examine the proposed experimental design without completing the entire dataset.

## Reviewer Classification Standard

Each claim should be evaluated exclusively against its supplied evidence.

| Classification | Definition |
|---|---|
| SUPPORTED | The evidence establishes the claim within its stated scope. |
| CONTRADICTED | The evidence establishes the negation of the claim. |
| NOT_ESTABLISHED | The available evidence establishes neither the claim nor its negation. |
| CONFLICTING | Comparable evidence supports both the claim and its negation. |

Reviewers should not introduce assumptions or infer authority, effectiveness, identity or security properties that the evidence does not establish.

## How to Participate

1. Download the research kit.
2. Select your preferred participation option.
3. Open a GitHub issue indicating your interest.
4. Complete your assessment independently.
5. Contact **lhmisme@protonmail.com** to agree private submission terms before sending completed assessments.

Use subject `SAC Independent Review`. See [submission instructions](SUBMISSION.md), [research status](RESEARCH-STATUS.md), and [licensing](LICENSE.md).

[Open a participation issue](https://github.com/LHMisme420/security-assurance-conservation/issues/new)

Please do not publish completed classifications in public issues. Independent assessments must remain separate until the review process is complete.

Public methodological criticism is welcome.

## Research Transparency

This initiative is currently in the development and independent review phase.

The existing dataset contains repeated template families and requires further diversification and independent validation.

Preliminary evidence-preservation tests do not establish comparative superiority, factual accuracy or security effectiveness.

The confirmatory experiment will not proceed until its methodological requirements are satisfied.

## Related Research Projects

- [MCP AuthScan](https://github.com/LHMisme420/mcp-authscan) — Authorization boundary assessment and verifiable security evidence.
- [MCP-SIU](https://github.com/LHMisme420/mcp-siu) — Security evidence investigation, fraud detection and chain-of-custody verification.
- [VATA-ASEF](https://github.com/LHMisme420/vata-asef) — Structured security evidence and claim qualification.

## Research Maintainer

**Leroy H. Mason**

Independent Security Researcher | VATA

[X — @Lhmisme](https://x.com/Lhmisme)

## Acknowledgments

Independent contributors may receive acknowledgment in resulting research publications, subject to their consent and the nature of their contributions.

## Research Philosophy

Evidence should never acquire authority simply because it moves through another system.

Integrity is not truth.

Authenticity is not authority.

Execution is not effectiveness.

**Security assurance must remain bounded by what the evidence actually establishes.**

---

**Security Assurance Conservation (SAC)**

Independent research. Open criticism. Reproducible evidence.
