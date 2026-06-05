---
name: sm-china-enterprise-data-restore
description: Use for Chinese enterprise analysis, especially financial statements, sales, deliveries, exports, inventory, receivables, notes payable, debt, cash flow, depreciation, impairment, supplier financing, and profit forecasts that require restoring surface data before inference.
---

# S/m China Enterprise Data Restore

Use this skill before forecasting Chinese enterprise performance.

## Non-Negotiable Rule

Do not use reported revenue, net profit, wholesale sales, delivery data, or export shipments directly as true economic state.

First restore the data.

## Workflow

1. Gather reported data from official reports, exchange filings, company releases, and reliable industry sources.
2. Separate surface sales from terminal demand.
3. Separate domestic demand from exports and overseas channel stocking.
4. Restore debt pressure: hard debt, notes, payables, receivables, supplier financing, customer financing, lease obligations.
5. Restore profit quality: gross margin, unit margin, R&D, depreciation, amortization, impairment, non-recurring gains, subsidy, disposal gains.
6. Compare cash flow against profit.
7. Identify entropy transfer: suppliers, dealers, banks, local governments, employees, consumers, overseas channels.
8. Forecast with ranges and falsifying signals.

## Load References

- Read `references/enterprise-restore.md` for the restoration method.
- Read `references/auto-company-checklist.md` for auto-sector sales and debt restoration.

## Output Pattern

Use:

`reported surface -> restored true demand -> restored debt pressure -> profit quality -> entropy transfer -> forecast`.

Always state which numbers are reported and which are model-restored.

