# Architecture and reference

[Back to the README](../README.md)

Every table is defined once, in a contract. People, AI agents and the pipeline all read that contract.

## The estate

| Domain | System | Bronze | Silver | Gold |
| --- | --- | --- | --- | --- |
| Inventory | masters | 1 | 1 | 1 |
| Inventory | stock | 2 | 2 | 5 |
| Members | crm | 3 | 4 | 3 |
| Products | masters | 3 | 3 | 4 |
| Reference | internal | 0 | 0 | 1 |
| Sales | feedback | 1 | 1 | 1 |
| Sales | online | 3 | 3 | 5 |
| Sales | pos | 2 | 2 | 6 |
| Sales | warehouse | 1 | 1 | 1 |
| Shared | shared | 0 | 0 | 3 |
| Suppliers | documents | 1 | 1 | 2 |
| Suppliers | procurement | 2 | 2 | 3 |
| Suppliers | receiving | 1 | 1 | 2 |

Bronze holds files as received. Silver holds typed, cleaned and checked rows. Gold holds facts, dimensions and products. Storage is one Unity Catalog catalog per domain. A row that fails a rule goes to the domain's `quarantine` tables with the rule it broke.

### What reads across systems

| System | Reads from |
| --- | --- |
| Inventory / stock | Inventory / masters, Products / masters |
| Sales / feedback | Products / masters |
| Sales / online | Products / masters |
| Sales / pos | Products / masters, Members / crm, Inventory / masters |
| Sales / warehouse | Sales / pos, Sales / online |
| Shared / shared | Members / crm, Sales / pos, Sales / online, Sales / feedback, Products / masters, Inventory / stock |
| Suppliers / documents | Products / masters |
| Suppliers / procurement | Inventory / masters, Products / masters |
| Suppliers / receiving | Products / masters, Inventory / masters |

## Where things live

| Path | What it holds |
| --- | --- |
| `contracts/<domain>/_domain.yaml` | Owner, service levels, data products, concepts and relationships |
| `contracts/<domain>/<system>/_system.yaml` | Storage, write strategy and the list of contracts |
| `contracts/<domain>/<system>/contracts/<layer>/` | One contract per table |
| `platform/databricks/` | What deploys and runs the contracts on Databricks |
| `platform/reports/` | Power BI semantic model and report |
| `docs/` | These guides |

Settings are inherited: domain, then system, then contract. Each level overrides the one above.

## Naming

| Item | Pattern | Example |
| --- | --- | --- |
| Contract | `<layer>_<system>_<entity>` | `silver_masters_store` |
| Gold | `gold_dim_`, `gold_fact_` | `gold_fact_stock_movement` |
| Pipeline | `pl_data_<domain>_<system>` | `pl_data_inventory_stock` |
| Added columns | `_lakelogic_*` | `_lakelogic_run_id` |

## Add a source system

1. Copy a `_system.yaml` to `contracts/<domain>/<system>/` and set its storage.
2. Add Bronze, Silver and Gold contracts, and list each with its `depends_on`.
3. Copy a data pipeline in `platform/databricks` and change the domain and system.
4. Add it to the mesh orchestrator after the systems it reads.
5. Run `python platform/scripts/validate_release.py`.
