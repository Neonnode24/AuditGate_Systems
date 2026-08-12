# Proxy Audit Walk-through (Fictional)

This page is a **public proxy scenario**. It demonstrates AuditGate end-to-end using fictional inputs and synthetic artifacts.

## Fictional project

**Project name:** Document Assembly Builder (proxy)

**General purpose:** Automate the creation of a structured report by filling bracket placeholders in a `.docx` template with:

- images (stored locally),
- short code snippets,
- and reviewer notes.

The builder outputs a final `.docx` and a small evidence packet.

## Scenario constraints (why proxy matters)

The real-life inspiration for a workflow may include private submissions, protected documents, or identifying details. For public demonstration, those are replaced with fictional template names, synthetic screenshots, and invented data.

## Gate 1: Read Requirement

**Requirement R1:** Produce `report.docx` from `template.docx` such that every placeholder is resolved.

**Validation plan (what counts as evidence):**

- Inspect the generated `.docx` to confirm placeholders are absent
- Record the placeholder count before/after generation

## Gate 2: Build Work Product

**Build output:** `report.docx` and `evidence.json`

**What evidence is captured during build:**

- placeholder inventory extracted from `template.docx`
- replacement map used during assembly

## Gate 3: Run or Test Output

**Test:** `docx-placeholder-builder --verify`

**Expected result:**

- verification passes (no unresolved placeholders)
- evidence.json matches the produced output

## Gate 4: Collect Evidence

**Evidence packet includes:**

- `evidence.json`
- a verification log excerpt (synthetic)
- a checksum of `report.docx` (synthetic example)

## Gate 5: Audit Against Requirement

**Audit question:** Does `report.docx` satisfy R1?

**Audit outcome:**

- unresolved placeholders = 0
- placeholder inventory before/after consistent
- evidence packet present and consistent

## Gate 6: Fix if Needed

**If audit fails:** stop advancement.

Examples of typical fixes:

- adjust placeholder classification
- update replacement matching logic
- add missing comment/code mappings

Then re-run the verify step and re-collect evidence.

## Gate 7: Lock Complete

When the audit passes, the requirement is marked **LOCKED COMPLETE**.

Subsequent edits may be allowed only for later requirements, not as silent modifications of the locked result.

## Gate 8: Next Requirement

Next requirement R2 could be something like:

**R2:** Ensure images are inserted in the correct order and appear within a target width range.

R2 is audited using its own requirement statement, own tests, and its own evidence.

