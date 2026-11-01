<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Structured Workflow Intelligence (SWI) V2</span></h1><h2><span>Modules 11–22 | Architecture, Governance, Evidence and Verification</span></h2><p><strong><span>Project:</span></strong><span> Structured Workflow Intelligence (SWI)</span><br><strong><span>Repository:</span></strong><span> </span><a href="https://github.com/Kelronmos/SWI-V2-Modules-11-22"><span>Kelronmos/SWI-V2-Modules-11-22</span></a><br><strong><span>Version:</span></strong><span> V2</span><br><strong><span>Documentation date:</span></strong><span> 1 November 2026</span><br><strong><span>License:</span></strong><span> Apache License 2.0</span><br><strong><span>Original architecture:</span></strong><span> Ronald Mosidila / Trusts Motion</span><br><strong><span>Documentation status:</span></strong><span> Technical project documentation. Individual claims remain subject to their stated evidence and verification boundaries.</span></p><div><hr></div><h1><span>1. Introduction</span></h1><p><span>Structured Workflow Intelligence (SWI) is an evidence-driven workflow governance architecture designed to distinguish information, evidence, admission, authority, permission, decisions and execution.</span></p><p><span>SWI V2 develops the foundation and governance boundaries established across the SWI module architecture.</span></p><p><span>Its central objective is to ensure that a system does not treat the presence of information, successful processing, a matching condition, a cryptographic signature or a successful test as sufficient authority to perform an action.</span></p><p><span>SWI approaches workflow intelligence through structured boundaries, explicit contracts, evidence requirements, controlled transitions and independently reviewable results.</span></p><p><span>The architecture follows one fundamental principle:</span></p><p><strong><span>A system must demonstrate what it claims before that claim can be relied upon.</span></strong></p><p><span>SWI is not defined by the number of features implemented. It is defined by the integrity of the boundaries between what is known, what is demonstrated, what is permitted and what can actually happen.</span></p><h1><span>2. The Fundamental SWI Doctrine</span></h1><p><span>The following distinctions are mandatory throughout the architecture.</span></p><pre><code><span>DATA ≠ EVIDENCE
EVIDENCE ≠ ADMISSION
ADMISSION ≠ AUTHORIZATION
AUTHORIZATION ≠ ACTION

DESIGN ≠ IMPLEMENTED
IMPLEMENTED ≠ TESTED
TESTED ≠ PROVEN
PROVEN ≠ SEALED
SEALED ≠ PRODUCTION AUTHORIZED</span></code></pre><p><span>Additional governing principles:</span></p><pre><code><span>MATCH ≠ PERMIT ≠ EXECUTE

CAPABILITY ≠ PERMISSION

INSTRUCTION ≠ AUTHORIZATION

SIGNATURE ≠ AUTHORITY

CI_GREEN ≠ SWI_AUTHORIZED

UNKNOWN ≠ FALSE</span></code></pre><p><span>These distinctions prevent a system from upgrading its own status merely because an earlier operation succeeded.</span></p><p><span>For example:</span></p><ul><li><p><span>A valid hash establishes an integrity relationship, not factual truth.</span></p></li><li><p><span>A successful test establishes the tested behaviour within its scope, not universal correctness.</span></p></li><li><p><span>A signature establishes a cryptographic verification result, not necessarily the authority of the signer.</span></p></li><li><p><span>A matching identity does not establish permission to execute.</span></p></li><li><p><span>A green CI pipeline does not automatically establish production authorization.</span></p></li></ul><h1><span>3. Architecture Overview</span></h1><p><span>SWI V2 follows a controlled evidence and workflow progression.</span></p><pre><code><span>V1 FOUNDATION EVIDENCE
        |
        v
M11 FOUNDATION ADMISSION
        |
        v
ADMITTED INPUT
        |
        v
M12 EVIDENCE NORMALIZATION
        |
        v
M13 CONTEXT BINDING
        |
        v
M14 CONSTRAINT RESOLUTION
        |
        v
M15 AUTHORITY AND PERMISSION
        |
        v
M16 DECISION PREPARATION
        |
        v
M17 DECISION ENFORCEMENT
        |
        v
M18 EXECUTION CONTROL
        |
        v
M19 OUTCOME VERIFICATION
        |
        v
M20 EVIDENCE AND RECEIPT
        |
        v
M21 CONTINUITY AND RECOVERY
        |
        v
M22 V2 CLOSURE</span></code></pre><p><span>This is the intended module architecture, not a statement that every stage is implemented.</span></p><p><span>Each transition requires its own contract, implementation, tests, evidence and governance decision.</span></p><p><span>A future module cannot inherit the implementation or verification status of a previous module.</span></p><h1><span>4. Modules 11–22</span></h1>
Module | Name | Intended responsibility
-- | -- | --
M11 | Foundation Admission | Admission of foundation evidence
M12 | Evidence Normalization | Deterministic evidence normalization
M13 | Context Binding | Establishing the relevant context boundary
M14 | Constraint Resolution | Identifying applicable constraints
M15 | Authority & Permission | ALLOW, DENY or UNRESOLVED
M16 | Decision Preparation | Preparing a DecisionCandidate
M17 | Decision Enforcement | Producing an EnforcedDecision
M18 | Execution Control | Controlling execution and recording results
M19 | Outcome Verification | Verifying reported outcomes
M20 | Evidence & Receipt | Producing a V2Receipt
M21 | Continuity & Recovery | Determining continuation or HALT
M22 | V2 Closure | Producing a closure record

<div><hr></div><p><strong><span>SWI V2 — Structured Workflow Intelligence</span></strong></p><p><em><span>Evidence before claims. Boundaries before execution. Authorization before action.</span></em></p></body></html><!--EndFragment-->
</body>
</html># Structured Workflow Intelligence (SWI) V2
## Modules 11–22 | Architecture, Governance, Evidence and Verification

**Project:** Structured Workflow Intelligence (SWI)  
**Repository:** [[Kelronmos/SWI-V2-Modules-11-22](https://github.com/Kelronmos/SWI-V2-Modules-11-22)](https://github.com/Kelronmos/SWI-V2-Modules-11-22)  
**Version:** V2  
**Documentation date:** 1 November 2026  
**License:** Apache License 2.0  
**Original architecture:** Ronald Mosidila / Trusts Motion  
**Documentation status:** Technical project documentation. Individual claims remain subject to their stated evidence and verification boundaries.

---

# 1. Introduction

Structured Workflow Intelligence (SWI) is an evidence-driven workflow governance architecture designed to distinguish information, evidence, admission, authority, permission, decisions and execution.

SWI V2 develops the foundation and governance boundaries established across the SWI module architecture.

Its central objective is to ensure that a system does not treat the presence of information, successful processing, a matching condition, a cryptographic signature or a successful test as sufficient authority to perform an action.

SWI approaches workflow intelligence through structured boundaries, explicit contracts, evidence requirements, controlled transitions and independently reviewable results.

The architecture follows one fundamental principle:

**A system must demonstrate what it claims before that claim can be relied upon.**

SWI is not defined by the number of features implemented. It is defined by the integrity of the boundaries between what is known, what is demonstrated, what is permitted and what can actually happen.

# 2. The Fundamental SWI Doctrine

The following distinctions are mandatory throughout the architecture.

```text
DATA ≠ EVIDENCE
EVIDENCE ≠ ADMISSION
ADMISSION ≠ AUTHORIZATION
AUTHORIZATION ≠ ACTION

DESIGN ≠ IMPLEMENTED
IMPLEMENTED ≠ TESTED
TESTED ≠ PROVEN
PROVEN ≠ SEALED
SEALED ≠ PRODUCTION AUTHORIZED
```

Additional governing principles:

```text
MATCH ≠ PERMIT ≠ EXECUTE

CAPABILITY ≠ PERMISSION

INSTRUCTION ≠ AUTHORIZATION

SIGNATURE ≠ AUTHORITY

CI_GREEN ≠ SWI_AUTHORIZED

UNKNOWN ≠ FALSE
```

These distinctions prevent a system from upgrading its own status merely because an earlier operation succeeded.

For example:

- A valid hash establishes an integrity relationship, not factual truth.
- A successful test establishes the tested behaviour within its scope, not universal correctness.
- A signature establishes a cryptographic verification result, not necessarily the authority of the signer.
- A matching identity does not establish permission to execute.
- A green CI pipeline does not automatically establish production authorization.

# 3. Architecture Overview

SWI V2 follows a controlled evidence and workflow progression.

```text
V1 FOUNDATION EVIDENCE
        |
        v
M11 FOUNDATION ADMISSION
        |
        v
ADMITTED INPUT
        |
        v
M12 EVIDENCE NORMALIZATION
        |
        v
M13 CONTEXT BINDING
        |
        v
M14 CONSTRAINT RESOLUTION
        |
        v
M15 AUTHORITY AND PERMISSION
        |
        v
M16 DECISION PREPARATION
        |
        v
M17 DECISION ENFORCEMENT
        |
        v
M18 EXECUTION CONTROL
        |
        v
M19 OUTCOME VERIFICATION
        |
        v
M20 EVIDENCE AND RECEIPT
        |
        v
M21 CONTINUITY AND RECOVERY
        |
        v
M22 V2 CLOSURE
```

This is the intended module architecture, not a statement that every stage is implemented.

Each transition requires its own contract, implementation, tests, evidence and governance decision.

A future module cannot inherit the implementation or verification status of a previous module.

# 4. Modules 11–22

| Module | Name | Intended responsibility |
|---|---|---|
| M11 | Foundation Admission | Admission of foundation evidence |
| M12 | Evidence Normalization | Deterministic evidence normalization |
| M13 | Context Binding | Establishing the relevant context boundary |
| M14 | Constraint Resolution | Identifying applicable constraints |
| M15 | Authority & Permission | ALLOW, DENY or UNRESOLVED |
| M16 | Decision Preparation | Preparing a DecisionCandidate |
| M17 | Decision Enforcement | Producing an EnforcedDecision |
| M18 | Execution Control | Controlling execution and recording results |
| M19 | Outcome Verification | Verifying reported outcomes |
| M20 | Evidence & Receipt | Producing a V2Receipt |
| M21 | Continuity & Recovery | Determining continuation or HALT |
| M22 | V2 Closure | Producing a closure record |

These are architectural responsibilities. The existence of a specification or module name does not establish an operational implementation.

## 4.1 M11 — Foundation Admission

M11 is responsible for admitting foundation evidence through a defined validation boundary.

Its documented flow is:

```text
Serialized V1 Evidence
        |
        v
Schema Validation
        |
        v
Integrity Validation
        |
        v
Verification Status Validation
        |
        v
AdmittedInput
        |
        v
Post-Admission Seal
```

The documented historical M11 seal is associated with:

- V2 commit: `1d6d7dc250df80f39aa60bd8da812c9ae3efebec`
- V1 commit: `e0c6a521d7965c46c18464edc5dc6fbd8f9e254c`
- GitHub Actions run: `35253244912`
- Workflow: `two_checkout_travel.yml`

Evidence:

[[M11 Seal Record](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/M11_SEAL_RECORD.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/M11_SEAL_RECORD.md)

[[Two-Checkout CI Status](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/TWO_CHECKOUT_CI_STATUS.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/TWO_CHECKOUT_CI_STATUS.md)

The seal is limited to the documented post-admission cryptographic continuity path.

It does not establish factual truth, production key management, CRTG, universal verification or production authorization.

## 4.2 M12 — Evidence Normalization

M12 is named the Mastery Archive, with the pre-name Knowledge Anchor.

Its frozen contract specifies:

- Input must be an actual M11 `AdmittedInput`.
- Raw dictionaries and arbitrary objects must be rejected.
- Evidence identity must be preserved.
- Provenance must be preserved.
- Integrity references must be preserved.
- Admission markers must be preserved.
- Normalization must be deterministic.
- The original admitted input must not be mutated.
- No factual truth or authorization upgrade may be invented.

Intended transformation:

```text
AdmittedInput
      |
      v
M12 Normalization
      |
      v
NormalizedEvidence
```

Current documented state:

```text
CONTRACT = FROZEN
IMPLEMENTATION = NOT STARTED
SEAL = NOT CLAIMED
```

M12 must not silently become a semantic knowledge engine, AI safety evaluator, identity verifier or authorization system.

Reference:

[[M12 Contract](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/M12_CONTRACT.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/M12_CONTRACT.md)

## 4.3 M13–M22

These modules have defined architectural responsibilities but remain subject to their individual development and acceptance gates.

No module should be marked complete merely because its interface, specification, placeholder or type definition exists.

# 5. Governing Authorization Formula

SWI's governing permit formula is:

```text
Permit(a) ⟺
∀L,G,S,H:
C(a) ⊆ L ∩ G ∩ S ∩ H
∧ E(a) ≠ ∅
```

Where:

- `a` represents the proposed action.
- `C(a)` represents the constraints applicable to the action.
- `L` represents the applicable legal or policy boundary.
- `G` represents the governance boundary.
- `S` represents the security boundary.
- `H` represents the human authority boundary.
- `E(a)` represents the required evidence supporting the action.

The formula expresses the requirement that applicable constraints must be satisfied across the relevant boundaries and that supporting evidence must exist.

A formula or evaluator alone does not establish that the surrounding runtime, authority source, evidence or enforcement mechanism is correctly bound.

The implementation must demonstrate the complete decision path.

Reference:

[[SWI Governing Permit](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/swi_v2/kernel/governing_permit.py)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/swi_v2/kernel/governing_permit.py)

# 6. The Evidence Lifecycle

SWI distinguishes the following states:

| State | Meaning |
|---|---|
| PROPOSED | A claim or design has been proposed |
| IMPLEMENTED | Corresponding implementation exists |
| TESTED | Defined tests have been executed |
| CI-VERIFIED | The relevant CI workflow passed |
| AUDITED | A documented audit examined the specified scope |
| PROVEN | The defined proof obligations have been satisfied |
| SEALED | An explicit governance seal has been issued |
| INDEPENDENTLY VERIFIED | An independent reviewer has reproduced or verified the defined claim |
| PRODUCTION AUTHORIZED | A separate production authorization decision exists |

These are not interchangeable labels.

Default safety posture:

```text
PROVEN = NO
SEALED = NO
PRODUCTION_AUTHORIZED = NO
```

A status can only change through the relevant evidence and authorization process.

# 7. Evidence and Provenance

SWI requires claims to be traceable to their underlying evidence.

A technical claim should identify:

1. The claim being made.
2. The applicable source.
3. The repository and commit.
4. The implementation path.
5. The corresponding tests.
6. The execution result.
7. The CI run, where applicable.
8. The scope of the result.
9. The limitations.
10. The next required verification step.

Recommended evidence structure:

```text
CLAIM
  |
  v
SOURCE
  |
  v
IMPLEMENTATION
  |
  v
TEST
  |
  v
RESULT
  |
  v
LIMITATION
  |
  v
INDEPENDENT REVIEW
  |
  v
GOVERNANCE DECISION
```

An evidence package must not be confused with proof that the represented real-world event actually occurred.

# 8. Cryptographic Integrity and Trust Boundaries

The documented M11 implementation uses:

- SHA-256 commitments.
- Domain-separated hash chains.
- Merkle tree verification.
- Ed25519 signatures.
- Strict canonicalization.

These mechanisms provide defined cryptographic integrity and verification properties within the documented implementation.

However:

```text
HASH ≠ FACTUAL TRUTH
SIGNATURE ≠ AUTHORITY
INTEGRITY ≠ AUTHENTICITY
AUTHENTICITY ≠ PERMISSION
REPLAY RECORD ≠ DURABLE REPLAY
```

Production key custody, HSM integration, key rotation and CRTG remain outside the documented M11 seal.

# 9. S9 — Formal Security Examination

S9 is an important research and adversarial examination area within SWI.

Its purpose is to examine whether the governing architecture maintains its boundaries when confronted with invalid, incomplete, contradictory or manipulated conditions.

The examination should include:

- Invalid evidence.
- Missing authority.
- Incorrect scope.
- Conflicting constraints.
- Tampered inputs.
- Replay attempts.
- Invalid transitions.
- Empty or insufficient evidence.
- Forged authorization claims.
- Attempts to bypass enforcement.

S9 must be assessed against reproducible proof obligations and explicit counterexamples.

Current documented global status:

```text
S9 = NOT PROVEN
```

A formal attack document, generated proof package or passing test does not automatically establish a complete formal proof.

Reference:

[[S9 Mathematical Attack](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/formal/S9_MATHEMATICAL_ATTACK_2026-09-24.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/formal/S9_MATHEMATICAL_ATTACK_2026-09-24.md)

# 10. Testing and Continuous Integration

SWI uses automated tests and CI to evaluate specific implementation properties.

Developers can obtain the repository:

```bash
git clone https://github.com/Kelronmos/SWI-V2-Modules-11-22.git

cd SWI-V2-Modules-11-22

pip install -r requirements.txt

python -m pytest -q
```

The two-checkout workflow is particularly important because it separates the V1 evidence producer from the V2 consumer.

The documented workflow examines:

1. V1 evidence production.
2. Evidence transfer.
3. V2 admission without importing V1 internals.
4. Valid evidence acceptance.
5. Tampered evidence rejection.
6. Integrity failure rejection.
7. Post-admission sealing.
8. Verification and tamper rejection.
9. V2 test execution.

CI results must always be matched against the exact commit being evaluated.

A green CI result does not automatically extend a historical seal to later commits.

Reference:

[[GitHub Actions](https://github.com/Kelronmos/SWI-V2-Modules-11-22/actions)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/actions)

[[Two-Checkout Workflow](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/.github/workflows/two_checkout_travel.yml)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/.github/workflows/two_checkout_travel.yml)

# 11. ISO and Compliance Claims

SWI documentation must distinguish between:

- Standards research.
- Requirement mapping.
- Compatibility claims.
- Implemented controls.
- Test evidence.
- Independent assessment.
- Certification.

An ISO-related claim must identify the particular standard, applicable requirement, SWI component, evidence, test and verification scope.

A repository document or self-generated compatibility report is not an ISO certification.

No ISO conformity, certification or universal compliance should be claimed without the appropriate independent assessment and supporting evidence.

# 12. Security and Failure Handling

SWI's security approach is based on explicit boundaries and refusal when required conditions are not established.

Expected behaviour includes:

- Reject invalid inputs.
- Reject unsupported objects.
- Reject missing required evidence.
- Reject invalid authority.
- Reject scope mismatches.
- Prevent silent status upgrades.
- Preserve historical evidence.
- Record failures and limitations.
- Avoid executing when required authorization is unresolved.

The following distinction is fundamental:

```text
UNKNOWN ≠ FALSE
```

Unknown information must not be silently converted into a successful authorization condition.

A failure to establish permission must not become permission to proceed.

Security reporting:

[[Repository Security Policy](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/SECURITY.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/SECURITY.md)

# 13. Development and Contribution

SWI V2 welcomes developers, researchers, security reviewers and independent implementers.

The contribution process follows:

```text
PROPOSAL
   |
   v
BOUNDARY REVIEW
   |
   v
CONTRACT
   |
   v
IMPLEMENTATION
   |
   v
TESTING
   |
   v
DOCUMENTED RESULTS
   |
   v
CI
   |
   v
INDEPENDENT REVIEW
   |
   v
GOVERNANCE DECISION
```

Every pull request should describe:

- What is being changed?
- Why is the change necessary?
- Which contract governs it?
- Which files were modified?
- Which tests were added?
- What results were observed?
- What limitations remain?
- Which existing boundaries could be affected?

Historical evidence must not be rewritten to make new changes appear covered by an earlier verification event.

M11's historical seal must remain distinct from later technical changes.

Reference:

[[Contributing Guidelines](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/CONTRIBUTING.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/CONTRIBUTING.md)

# 14. Development Roadmap

The intended controlled development progression is:

1. Preserve and independently review the M11 historical seal.
2. Complete the required foundation and trust prerequisites.
3. Maintain the M12 frozen contract.
4. Implement M12 against its actual contract.
5. Test rejection, determinism, immutability and isolation.
6. Establish reproducible CI evidence.
7. Conduct an audit and independent rediscovery.
8. Issue a separate M12 seal only if its requirements are satisfied.
9. Unlock M13 through its own controlled development process.
10. Repeat the process for subsequent modules.

No automatic bulk completion of M13–M22 is permitted.

# 15. What SWI V2 Does Not Claim

For technical and public accuracy, the following must remain explicit:

- A complete operational M11–M22 pipeline is not established.
- M12 normalization is not yet implemented.
- M13–M22 must not be represented as completed.
- S9 is not proven.
- Durable replay is not implemented.
- CRTG is not implemented.
- Production key management is not established.
- Factual truth is not established by cryptographic integrity.
- ISO certification is not established.
- Production authorization is not granted by a green CI pipeline.

These limitations are part of the architecture's documentation, not weaknesses to hide.

# 16. Project Philosophy

SWI is built around a simple idea:

**The ability to perform an action must never be confused with the authority to perform it.**

The system must be able to explain what it received, what it validated, what it rejected, what it permitted, what it executed and what evidence supports the result.

A successful operation is not a substitute for accountability.

A documented capability is not an implemented capability.

A green status is not proof.

The objective is to build intelligence infrastructure in which evidence, governance, human authority and execution remain distinguishable and independently examinable.

---

# 17. Primary Repository Links

| Resource | Link |
|---|---|
| Repository | [[SWI V2](https://github.com/Kelronmos/SWI-V2-Modules-11-22)](https://github.com/Kelronmos/SWI-V2-Modules-11-22) |
| Source code | [[swi_v2](https://github.com/Kelronmos/SWI-V2-Modules-11-22/tree/main/swi_v2)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/tree/main/swi_v2) |
| Documentation | [[docs](https://github.com/Kelronmos/SWI-V2-Modules-11-22/tree/main/docs)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/tree/main/docs) |
| M11 seal | [[M11 Seal Record](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/M11_SEAL_RECORD.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/M11_SEAL_RECORD.md) |
| Module status | [[Module Status](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/MODULE_STATUS.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/MODULE_STATUS.md) |
| M12 contract | [[M12 Contract](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/M12_CONTRACT.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/M12_CONTRACT.md) |
| Module specifications | [[Modules 12–22](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/MODULES_12_22_SPECIFICATION.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/MODULES_12_22_SPECIFICATION.md) |
| CI status | [[Two-Checkout CI](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/TWO_CHECKOUT_CI_STATUS.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/docs/TWO_CHECKOUT_CI_STATUS.md) |
| Security | [[Security Policy](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/SECURITY.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/SECURITY.md) |
| Contributions | [[Contributing](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/CONTRIBUTING.md)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/CONTRIBUTING.md) |
| Actions | [[CI Workflows](https://github.com/Kelronmos/SWI-V2-Modules-11-22/actions)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/actions) |
| License | [[Apache 2.0](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/LICENSE)](https://github.com/Kelronmos/SWI-V2-Modules-11-22/blob/main/LICENSE) |

---

**SWI V2 — Structured Workflow Intelligence**

*Evidence before claims. Boundaries before execution. Authorization before action.*
