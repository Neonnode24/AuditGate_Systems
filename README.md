# AuditGate Systems

> Requirement → Build → Test → Evidence → Audit → Lock Complete

AuditGate Systems is a quality-control framework for technical and documentation-heavy projects. It adds verification gates so work cannot advance until evidence shows a requirement was met.

Rather than asking “Did I finish?”, AuditGate asks: **Can I prove the requirement was met?**

This repository is the **public proxy edition**. It describes the system and method only. It does not include private creative work, personal records, or institutional assignment materials.

> This project was developed as a reusable technical tool for structured verification workflows. The repository contains synthetic examples and generalized documentation only.

## Core loop

```text
Requirement → Build → Test → Evidence → Audit → Lock Complete → Next
```

On audit failure: Stop → Fix → Re-test → Re-audit. No advancement until the gate passes.

## Definition of done

A task is complete only when:

1. The requirement is understood  
2. The work product exists  
3. Output has been tested  
4. Evidence has been captured  
5. Audit against the requirement has passed  
6. Status is set to **LOCKED COMPLETE**

## Repository map

| Path | Purpose |
|---|---|
| `audit-framework/` | Core model and lock protocol |
| `templates/` | Reusable audit / evidence / postmortem cards |
| `proxy-examples/` | Fictional scenarios for demos |
| `PROXY_AUDITWORKFLOW.md` | End-to-end gate walk-through (document assembly proxy) |

## Privacy

See [PRIVACY_POLICY.md](PRIVACY_POLICY.md). Public materials must use fabricated proxy scenarios whenever the originating work cannot be shared.
