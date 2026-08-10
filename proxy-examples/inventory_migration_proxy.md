# Proxy example — fictional inventory migration

**Scenario:** Contoso Labs is migrating a toy inventory database. Before each milestone, an AuditGate card must lock complete.

**Sample requirement:** All SKU rows in `staging_inventory` must have non-null `sku_id` and `qty_on_hand >= 0`.

**Mock evidence:** Query result CSV with synthetic SKUs (`SKU-1001` …), screenshot of a green test run, checklist tick for “null check passed”.

This example is fabricated for portfolio demonstration.
