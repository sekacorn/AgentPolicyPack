# NIST unofficial mapping

Status: **maintained mapping, reviewed by the project owner.** Re-check on every release (see Maintenance).

This page is an **unofficial mapping**. It shows where released AgentPolicyPack
features may be relevant to:

- the four functions of the NIST AI Risk Management Framework (AI RMF 1.0, NIST
  AI 100-1);
- selected controls in NIST SP 800-53 Revision 5.

It is a reading aid for people who already use those documents.

**This page is a mapping aid, not an attestation of NIST AI RMF conformance**,
and not an attestation that any SP 800-53 control is implemented. NIST has not
reviewed this mapping, and no assessor has evaluated AgentPolicyPack against
either document.

**This is not legal or compliance advice.** The mapping makes no conformity
claim of any kind. Using AgentPolicyPack doesn't establish that an organization
or system has achieved any AI RMF outcome or put any SP 800-53 control in place.
Whether a control is in place depends on the whole system and its operation, and
an assessor decides. Most of the controls below also need things this library
doesn't do (see "Not covered").

## Scope and sources

- **Features:** only those in the released package `agentpolicypack 0.2.0b1`
  (tag `v0.2.0b1`). The PyPI files were uploaded on 2026-08-12 by the release
  workflow run that the `v0.2.0b1` tag push triggered. Features on `main` that are not yet released are listed under
  "Not mapped yet" and are left out of the tables.
- **AI RMF:** NIST AI 100-1, *Artificial Intelligence Risk Management Framework
  (AI RMF 1.0)*, January 2023, <https://doi.org/10.6028/NIST.AI.100-1>. Subcategory IDs follow the AI RMF Core. The quoted
  subcategory text was checked against the Core tables in the NIST AI 100-1 PDF.
  NIST says a revision of the AI RMF is in progress. This page maps against 1.0
  only. The framework describes itself as voluntary.
- **SP 800-53:** NIST SP 800-53 Rev. 5, *Security and Privacy Controls for
  Information Systems and Organizations*, <https://doi.org/10.6028/NIST.SP.800-53r5>. Control IDs and titles were checked
  against NIST's OSCAL catalog for Rev. 5 (catalog release 5.2.0). Enhancements
  are written `CM-3(2)`.
- **Relationship words:** "relevant to" means the feature produces an artifact or
  behavior a practitioner may use while working on that outcome or control.
  "Partial" means the feature touches only a narrow part of it.

## Released features referenced

| ID | Feature (0.2.0b1) | Where |
|---|---|---|
| F1 | Bounded, strict loading of YAML and JSON bundles and requests: size limits, bounded structure, duplicate-key rejection, no YAML anchors, aliases or explicit tags, and strict models that reject unknown fields. | `docs/security.md` |
| F2 | Structural and semantic validation and lint, with stable finding codes. | `agentpolicy validate`, `agentpolicy lint` |
| F3 | Fail-closed evaluation. An invalid bundle evaluates to `indeterminate` with a deny-equivalent `effective_decision`. `default_decision` defaults to `deny`. | `docs/policy-format.md` |
| F4 | Target matching on subjects (IDs, roles, trust levels), actions, resources, tools, models (provider, name, family, hosting), providers (name, trust level) and environments. | `targets` |
| F5 | Deterministic conflict strategies. The default is `deny_overrides`. | `conflict_strategy` |
| F6 | Effects `allow`, `deny`, `require_review`, `limit`, `redact` and `log_only`. Structured obligations (`audit`, `redact`, `mask`, `require_review`, `enforce_limit`, `notify`, `retain_evidence`, `attach_policy_context`) are returned to the caller. They are not executed. | `effect`, `obligations` |
| F7 | Quantitative limits: cost (exact `Decimal`), tokens, tool calls, agent steps and retries. A limit that is exceeded makes an allowed request effectively denied. | `limits`, `effective_decision` |
| F8 | Deterministic normalization, bundle digest, request digest, decision ID, and per-policy evidence (matched, effect, reason). | `agentpolicy normalize`, `agentpolicy digest`, `Decision` |
| F9 | Embedded policy tests (including `expect_effective_decision`) and policy-test coverage. | `agentpolicy test`, `agentpolicy coverage` |
| F10 | Offline batch simulation, two-bundle comparison, and a conservative diff that labels changes `security_relaxation`, `tightening`, `potentially_breaking` or `informational`. | `agentpolicy simulate`, `compare`, `diff` |

AgentPolicyPack returns decisions. **The calling system enforces them.**
AgentPolicyPack doesn't block, log, store, notify or review anything by itself.

## AI RMF 1.0

### GOVERN

| Subcategory | Relevant features | Note |
|---|---|---|
| GOVERN 1.4: "The risk management process and its outcomes are established through transparent policies, procedures, and other controls based on organizational risk priorities." | F2, F8, F9 | Rules are readable, version-controlled data with digests and tests. Partial: a bundle states the rules only for the agent actions it covers. |
| GOVERN 3.2: "Policies and procedures are in place to define and differentiate roles and responsibilities for human-AI configurations and oversight of AI systems." | F4, F6 | Subject role targets and the `require_review` effect can state which actions need a human. Who reviews, and how, is decided outside this library. |
| GOVERN 6.1: "Policies and procedures are in place that address AI risks associated with third-party entities, including risks of infringement of a third-party's intellectual property or other rights." | F4 | Model and provider targets (name, trust level, hosting) can restrict which third-party models a request may use. Partial. |

### MAP

| Subcategory | Relevant features | Note |
|---|---|---|
| MAP 3.5: "Processes for human oversight are defined, assessed, and documented in accordance with organizational policies from the GOVERN function." | F6, F9 | `require_review` rules, plus embedded tests that assert when review is required, document an oversight rule and check it. They don't check the review process itself. |
| MAP 4.2: "Internal risk controls for components of the AI system, including third-party AI technologies, are identified and documented." | F4, F7, F8 | A bundle identifies the controls applied to tools, models and providers. Its digest identifies the exact version. Partial. |

### MEASURE

| Subcategory | Relevant features | Note |
|---|---|---|
| MEASURE 2.1: "Test sets, metrics, and details about the tools used during TEVV are documented." | F9, F10 | Applies to testing the **policy layer** only: embedded tests, coverage and request batches. It is not TEVV of a model or of the AI system. |
| MEASURE 2.8: "Risks associated with transparency and accountability – as identified in the MAP function – are examined and documented." | F8 | Each decision carries the matched policy IDs, the controlling policy, reasons, and bundle and request digests. A caller can keep these as an explanation of the decision. Partial. |

### MANAGE

| Subcategory | Relevant features | Note |
|---|---|---|
| MANAGE 1.3: "Responses to the AI risks deemed high priority, as identified by the MAP function, are developed, planned, and documented. Risk response options can include mitigating, transferring, avoiding, or accepting." | F6, F7 | Rules can record a chosen response: `deny` (avoid), `limit`, `redact` or `require_review` (mitigate), `log_only` (accept, with a record). The risk analysis that picks the response is outside this library. |
| MANAGE 2.4: "Mechanisms are in place and applied, and responsibilities are assigned and understood, to supersede, disengage, or deactivate AI systems that demonstrate performance or outcomes inconsistent with intended use." | F3, F6 | `deny` rules and deny-by-default can tell a caller to stop an action. Partial: the caller has to obey, and the library can't detect performance problems. |
| MANAGE 3.1: "AI risks and benefits from third-party resources are regularly monitored, and risk controls are applied and documented." | F4, F8 | Only the "risk controls are applied and documented" part, for model and provider use. No monitoring. |

## NIST SP 800-53 Rev. 5

| Control | Title | Relevant features | Note |
|---|---|---|---|
| AC-3 | Access Enforcement | F3, F4, F5 | Can act as the decision point for agent actions. Enforcement is the caller's job, and it is required for the control. |
| AC-4 | Information Flow Enforcement | F4 | Model hosting and provider targets, combined with request data classifications in conditions, can deny sending classified data to external models. Decision only. |
| AC-6 | Least Privilege | F3, F4 | Deny-by-default bundles with narrow per-tool and per-role allow rules can express least privilege for agents. Partial. |
| AU-3 | Content of Audit Records | F6, F8 | Decision IDs, digests, matched policies, reasons and `audit`/`retain_evidence` obligations give the caller content for its audit records. The library writes no audit records (AU-12 is not covered). |
| CM-2 | Baseline Configuration | F8 | A normalized, digested bundle kept in version control can serve as the baseline for agent governance rules. |
| CM-3 | Configuration Change Control | F10 | `diff` labels each bundle change, including `security_relaxation`, for change review. Approving the change is outside this library. |
| CM-3(2) | Testing, Validation, and Documentation of Changes | F2, F9, F10 | Validation, embedded tests and comparison can run in CI before a bundle change merges. |
| CM-4 | Impact Analyses | F10 | `simulate` and `compare` show how a change alters decisions for a batch of representative requests. Partial: only for the requests supplied. |
| CM-4(2) | Verification of Controls | F9 | Tests with `expect_effective_decision` check that rules still give the intended enforcement result after a change. |
| CM-7 | Least Functionality | F3, F4 | Tool and action allow-lists, with deny-by-default, can restrict which agent capabilities are permitted. Partial. |
| SA-9 | External System Services | F4 | Provider and model targets can restrict which external model services a request may use. The provider and its controls are outside this library. |
| SA-11 | Developer Testing and Evaluation | F9 | Policy tests and coverage, for the policy layer only. |
| SC-24 | Fail in Known State | F3 | An invalid bundle gives a deny-equivalent `indeterminate`, a known, defined result, for the policy decision only. |
| SI-7 | Software, Firmware, and Information Integrity | F8 | A bundle digest can show that a bundle differs from a trusted digest held elsewhere. Partial: bundles are not signed in 0.2.0b1. |
| SI-10 | Information Input Validation | F1, F2 | Bundles and requests are untrusted input: bounded, strictly parsed and validated. This covers inputs to this library only. |

## Not mapped yet (on `main`, not released)

- The provider `jurisdictions` target. It would relate to SA-9(5) (Processing,
  Storage, and Service Location) and GOVERN 6.1. The value is a caller
  declaration that the library never checks, so even after release it records a
  claim. It doesn't establish location.
- `examples/provider_governance/` and `examples/mcp_governance/`.

These rows are added when a release that contains them is published.

## Not covered

AgentPolicyPack doesn't provide:

- identity or authentication (IA family);
- audit record generation, storage or protection (AU-9, AU-12);
- secrets management;
- network or boundary protection (SC-7);
- process sandboxing;
- monitoring;
- incident response;
- risk assessment (RA family);
- hosted policy serving;
- signed bundles.

Mapping a feature to a control never covers these parts of it. See the
Limitations section of the README.

## Maintenance

- Re-check this page on every release: add newly released features, and remove
  any feature that changes.
- Cite control IDs exactly as the OSCAL catalog gives them. Don't paraphrase
  them into new IDs.
- Wording rules for this page: call it an "unofficial mapping", and use
  "relevant to" or "partial". Don't use words that state or imply a conformity
  result.
