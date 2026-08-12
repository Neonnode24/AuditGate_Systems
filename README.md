# AuditGate Systems (Public Portfolio Edition)

> Requirement → Build → Test → Evidence → Audit → Lock Complete

AuditGate Systems is a lightweight quality-control framework for complex work. It is designed to prevent dependency-chain failures—when a task looks finished, but hidden mistakes surface downstream.

This repository contains the **public/proxy** version of the framework: it describes the model and provides a fictional example that demonstrates the gates end-to-end.

## What problem it solves

Work often advances faster than verification. Without explicit checkpoints, later stages inherit unvalidated assumptions.

AuditGate replaces “Did I finish?” with “Can I prove the requirement was met?”

## Core model (the gates)

```text
Requirement
↓
Build Work Product
↓
Run or Test Output
↓
Collect Evidence
↓
Audit Against Requirement
↓
Fix if Needed
↓
Lock Complete
↓
Next Requirement
```

### Definition of “Lock Complete”

A requirement is not considered complete because work was performed. It is complete only when:

1. The requirement is understood
2. The work product exists
3. Tests (or validation) were executed
4. Evidence was captured
5. The audit compares output against the requirement
6. Documentation was updated to reflect the locked result

## Public/proxy rule

If the framework is demonstrated through a real workflow, the public version must use a **fabricated proxy scenario** that preserves the system design while replacing private content with fictional conditions and synthetic artifacts.

## Example: a fictional “Document Assembly Builder”

See [`PROXY_AUDITWORKFLOW.md`](PROXY_AUDITWORKFLOW.md) for a complete walk-through of how AuditGate would audit a tool that:

- fills placeholders in a `.docx` template,
- inserts synthetic images and code snippets,
- and produces a final evidence packet with a gate-by-gate audit.

