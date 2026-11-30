# TWGT Repository Integration Assurance Standard

**Status:** Proposed governance standard — requires human review and approval before adoption  
**Scope:** Every new or materially changed integration between a TWGT repository, service, workflow, agent, device, data store, or external system  
**Authority:** Human authority through the TWGT Control Nucleus  
**Enforcement principle:** Fail closed. Unknown is not pass. Automation may collect and evaluate evidence; it cannot authorize, approve, merge, or admit.

## Mission

Make every TWGT integration independently reviewable, provenance-preserving, least-privileged, contract-correct, test-enforced, reversible, and accountable to a human decision-maker.

Model A remains the publication model for TWGT Bridge: a strictly read-only collector produces evidence; a separate, human-triggered publisher may publish evidence to a new branch in the bridge repository only. Publication is not approval, merge, verification of the underlying change, or admission.

## Seven mandatory approval gates

Every integration must provide a completed gate record. Each gate is PASS, FAIL, or UNKNOWN. UNKNOWN blocks approval. A gate may be marked NOT_APPLICABLE only with a written rationale and human reviewer acceptance.

| Gate | Required evidence | Fail-closed condition |
|---|---|---|
| 1. Authority separation | Named human owner; capability map; read/write boundary; explicit list of forbidden actions; human approval, merge, and admission paths | Any automation can grant authority, approve, merge, or admit; an owner is missing |
| 2. Credential isolation | Credential identity, repository/resource scope, permissions, storage location, rotation/revocation procedure, and proof that read-only workers do not receive write credentials | Over-scoped, shared, exposed, untraceable, or unrevocable credentials; token scope cannot be established |
| 3. Evidence provenance | Source repository, immutable source commit SHA, ref, collection timestamp, collector version, workflow path/run ID/attempt, artifact identity and digest, manifest digest, schema version, and chain of custody | Missing identity or SHA; digest mismatch; mutable/unpinned source; unverifiable artifact origin |
| 4. Publication safety | Exact destination repository/path/ref; branch creation policy; collision behavior; retention; no-force-push behavior; source-repository read-only proof | Write outside the declared destination, overwrite, force-push, fallback to a protected branch, or automatic publication without explicit authorization |
| 5. CI and contract test enforcement | Executed positive and negative tests; fixture-to-schema/version mapping; workflow run URL/SHA; required-check configuration; fail-closed behavior for skipped/missing tests | Tests are skipped, vacuous, non-executed, optional, or report success when required evidence is missing |
| 6. Supply-chain and runtime security | Pinned third-party actions/dependencies; supported runtime; permissions review; injection review; artifact handling; SBOM/security scan where applicable | Unreviewed mutable action references, unbounded permissions, unsafe artifact execution, or unresolved critical vulnerability |
| 7. Human review and admission boundary | Independent reviewer identity and decision; review evidence; explicit merge authorization where applicable; separate admission record and authority | Evidence readiness treated as verification, approval, merge authorization, or admission |

## Required gate record

Each integration change must include a machine-readable record, linked to the exact source commit and PR:

- `integration_id`: stable, unique identifier
- `integration_version`: contract version
- `source`: repository, ref, immutable commit SHA
- `destination`: repository and exact write scope, or `read-only`
- `owner`: accountable human role (not an agent identity)
- `collector`: name/version and workflow path
- `provenance`: workflow run ID/attempt, artifact ID/name/digest, collection time, manifest digest
- `contracts`: schema IDs/versions and compatibility result
- `tests`: test and fixture inventory, expected results, executed run URL and commit SHA
- `gates`: seven gate outcomes, evidence references, reviewer notes
- `limitations`: UNKNOWN items, inaccessible sources, exclusions
- `decision`: recommendation only; no automated approval/admission value

The record must not contain credentials, tokens, private keys, or secret values.

## Evidence vocabulary

Evidence classes must be explicit: FACT, CLAIM, INFERENCE, HYPOTHESIS, FORECAST, ADVOCACY, UNKNOWN.

Lifecycle states must remain distinct: DESIRED, OBSERVED, VERIFIED, AUTHORIZED, ADMITTED, PERSISTED, RECONCILED.

- A workflow result is an observation, not proof that the underlying change is correct.
- A passing workflow alone never establishes VERIFIED.
- EVIDENCE_READY means only that configured collection checks completed.
- HELD means evidence is incomplete, inaccessible, malformed, or failed a required check.
- AUTHORIZED requires an explicit human authorization record.
- ADMITTED is a human-only decision by the designated authority.
- PERSISTED means a durable record exists; it does not imply admission.
- RECONCILED requires comparison against the authoritative source and recorded resolution of differences.

## TWGT Bridge Model A boundary

The bridge collector uses GET-only access and read-only source credentials. It may collect repository metadata, refs, commit/workflow/PR metadata and artifact evidence, then produce EVIDENCE_READY or HELD. A separate human-triggered publisher may write only to a new evidence branch in `twgt-bridge`, after verifying the source run and artifact provenance.

The bridge must never:
- write to a source repository;
- create/update/delete source refs, files, commits, PRs, comments, reviews, labels, releases, settings, or workflow runs;
- merge, approve, grant capabilities, authorize, or admit;
- publish PR comments or silently alter evidence;
- force-push, overwrite a historical evidence branch, or fall back to a protected branch.

AI-OS, orchestration, agent runtimes, and inference services remain execution/recommendation components, not governance authorities.

## Documentation and form handling

Every integration delivery must record READ and WRITE handling for documentation, forms, manifests, and evidence records:
- READ: identify the authoritative source, version/ref, access boundary, and evidence captured.
- WRITE: identify the exact destination, proposed artifact/path, authorizing human, review path, and rollback/retention behavior.
- If no write is authorized, state READ-ONLY and provide proposed patches separately.

## Approval rule

A human reviewer may recommend approval only when all seven gates are PASS, all NOT_APPLICABLE decisions are justified, no critical security/governance risk remains, and the evidence is bound to the exact PR head SHA. UNKNOWN is never converted to PASS. Human approval, merge authorization, and admission are separate decisions and must be recorded separately.

## Change and rollback

The integration owner must document compatibility impact, migration steps, rollback trigger, rollback owner, and preservation of historical evidence. Rollback must not delete or rewrite historical evidence. Breaking contract changes require an explicit version/migration plan and review by the owning contract authority.

## Review cadence

Review the gate record at initial design, before merge, after deployment/activation, after credential or contract changes, and during the weekly assurance review. A no-change review must still record the reviewed refs and evidence window.

## Adoption

This document is a proposed standard until a human reviewer approves and the relevant governance record is updated. No repository is automatically admitted into this standard by the presence of this file.
