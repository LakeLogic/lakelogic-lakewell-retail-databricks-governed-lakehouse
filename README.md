# LakeWell: a governed retail lakehouse

**How much of the sales figure can be tied to members, and why do two net sales figures differ?**

LakeWell is a fictional health and beauty retailer with stores, an online shop, a membership programme and an existing warehouse. Amounts are in Thai baht, VAT excluded.

Every table has an executable data contract holding its schema, owner, personal data flags, quality rules and service levels. The same file tells an AI agent what the data means and tells the pipeline how to run it. A row that breaks a rule is quarantined with the rule it broke.

LakeWell is fictional and all data is synthetic. Margin and repeat purchase are out of scope. No real company or person appears here.

|  |  |
| --- | --- |
| Domains | 7: Sales, Members, Products, Inventory, Suppliers, Reference, Shared |
| Systems | 13, each with a `_system.yaml` registry |
| Contracts | 78: 20 Bronze, 21 Silver, 37 Gold |
| Data products | 17, each owned by one domain |
| Sources | CSV, JSON and Parquet files, and PDF delivery notes |
| Platform | None needed: the contracts are the blueprint. Optional examples run it on Databricks or Microsoft Fabric |
| Optional delivery | [`platform/databricks`](platform/databricks): an Asset Bundle, one job per system. [`platform/fabric`](platform/fabric): data pipelines and shared notebooks |
| Runtime | [LakeLogic Core](https://github.com/LakeLogic/LakeLogic) 2.12.0 or later, spec in [Open Lakehouse Contract](https://github.com/LakeLogic/open-lakehouse-contract) |

## The business it describes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/lakewell_ontology_dark.svg">
  <img alt="LakeWell business ontology: 19 concepts; Product, Purchase order line, Till transaction, Online order and Store have the most links" src="docs/images/lakewell_ontology_light.svg" width="760">
</picture>

*The main business concepts, the key that joins them and the domain that owns each one. Circle size is how many Silver contracts carry the key. The [business case](docs/business-case.md) defines each one.*

## What gets deployed

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/lakewell_architecture_dark.png">
  <img alt="LakeWell architecture: contracts and test data drive LakeLogic Core, which builds one Unity Catalog catalog per domain, with quarantine and run history, on Databricks" src="docs/images/lakewell_architecture_light.png">
</picture>

## Data products

| Product | Domain | What it answers | Tables |
| --- | --- | --- | --- |
| Member Sales | Sales | Store sales each day, split into matched members, sales with no card and cards the CRM does not know. | `gold_fact_member_sales_daily` |
| Sales Reconciliation | Sales | The steps from the existing warehouse's net sales to the illustrative Finance figure, one rule at a time. | `gold_fact_sales_reconciliation` |
| Till Sales | Sales | Every store sale and return, line by line, with how it was paid. | `gold_fact_pos_transaction`, `gold_fact_pos_transaction_line`, `gold_dim_event_type`, `gold_dim_tender`, `gold_pos_dim_pos_code` |
| Online Orders | Sales | Online orders, what was in them and each change of status. | `gold_fact_online_order`, `gold_fact_online_order_event`, `gold_fact_online_order_line`, `gold_dim_online_order_status`, `gold_dim_online_order_event_status` |
| Customer Feedback | Sales | Ratings by day, channel, store and category, without the comment text. | `gold_fact_feedback_daily` |
| Members and Cards | Members | Each CRM record with its consent, and the member every loyalty card belongs to. | `gold_dim_member_card`, `gold_dim_crm_member`, `gold_dim_crm_member_status` |
| Product Pricing | Products | The product list with history, and the price of each product from each date. | `gold_dim_product`, `gold_fact_price_list`, `gold_fact_price_list_daily` |
| Promotions | Products | Which product was on offer, when, and by how much. | `gold_dim_promotion` |
| Stores | Inventory | The store list with region, format and history. | `gold_dim_store` |
| Stock Levels | Inventory | Units on hand in each store, for each product, each day. | `gold_fact_stock_snapshot`, `gold_fact_stock_snapshot_daily` |
| Stock Movements | Inventory | What moved stock in or out of a store, and how many units. | `gold_fact_stock_movement`, `gold_fact_stock_movement_daily`, `gold_dim_movement_type` |
| Supplier Purchase Orders | Suppliers | What was ordered from each supplier, for which store, and when it is due. | `gold_dim_supplier`, `gold_fact_purchase_order_line`, `gold_fact_purchase_order_line_daily` |
| Supplier Deliveries | Suppliers | What the delivery note says arrived, and what the store counted in. | `gold_fact_delivery_note_line`, `gold_fact_delivery_note_line_daily`, `gold_fact_goods_receipt_line`, `gold_fact_goods_receipt_line_daily` |
| Shared Calendar | Reference | One calendar that every domain joins to. | `gold_dim_date` |
| Store Trading | Shared | Each store's day in one row, with sales, products out of stock and customer ratings. | `gold_mart_store_trading_daily` |
| Stock Cover | Shared | How many days each product's stock will last at the rate it is selling. | `gold_mart_stock_cover` |
| Member 360 | Shared | One row per member who agreed to profiling, with store and online spend and feedback. | `gold_dim_member_360` |

## What you can learn

| Your focus | What to inspect |
| --- | --- |
| CRM | [`gold_fact_member_sales_daily`](contracts/sales/pos/contracts/gold/gold_fact_member_sales_daily.yaml): matched, no card and unknown card always add back to total store sales |
| Finance | [`gold_fact_sales_reconciliation`](contracts/sales/warehouse/contracts/gold/gold_fact_sales_reconciliation.yaml): two net sales figures and the rule behind each step between them |
| Store operations | [`gold_mart_store_trading_daily`](contracts/shared/shared/contracts/gold/gold_mart_store_trading_daily.yaml): sales, stock and ratings for each store on one row |
| Supply chain | [`gold_mart_stock_cover`](contracts/shared/shared/contracts/gold/gold_mart_stock_cover.yaml): days of stock left, empty when nothing sold instead of a false zero |
| Governance | [`silver_crm_member_match`](contracts/members/crm/contracts/silver/silver_crm_member_match.yaml): the matching rule written down. No name, email or phone reaches Gold |

## How AI agents work from it

Agents and engineers read and change the same files.

| What an agent needs | Where it is declared |
| --- | --- |
| What a field means | `description` on the field, in the contract |
| Who owns it | `ownership` in `_domain.yaml` |
| What is sensitive | `pii: true` on the field |
| How fresh and complete it should be | `slo` in `_domain.yaml` |
| What it depends on | `depends_on` in the system registry, `links` in the contract |
| Business concepts and how they relate | `concepts` and `relationships` in `_domain.yaml` |
| Agreed metrics | `metrics` in the contract |
| What went wrong | Quarantine rows and the run log |

A relationship, with the join columns written down:

```yaml
# contracts/sales/_domain.yaml
relationships:
- from: Till transaction
  verb: includes
  to: Till line
  cardinality: one_to_many
  x-columns:
    Till transaction: txn_id
    Till line: txn_id
```

An agreed metric, defined once:

```yaml
# contracts/inventory/stock/contracts/gold/gold_dim_movement_type.yaml
metrics:
- name: Movement Type Count
  also_called:
  - Movement Type Quantity
  of: Movement Type
  aggregation: count_distinct
  expr: movement_type_sk
  additivity: non_additive
  description: The total number of distinct movement types recorded in the system.
```

## Planted problems

The data generator plants these on purpose. The last column says what the contracts do with each one today.

| Problem | What happens |
| --- | --- |
| A till transaction arrives twice | Counted once in Silver |
| One person has two CRM records | Counted as one member |
| A member shows a replaced card | The sale still reaches the member |
| One store's new cards are missing from the CRM export | Sales kept and shown as unresolved until a mapping is approved |
| A till sale shows a card nobody knows | Sale kept, card flagged |
| A return arrives the next day | Deducted on the day of the return |
| An online order is cancelled after being counted as pending | Counted only once completed |
| A delivery is short of what was ordered | Both quantities kept. No Gold comparison yet |
| One store's stock file is late | Not marked yet |
| A stock file has two different counts for one product | Latest row kept. Not held for review yet |

## Sample report

[`platform/reports/`](platform/reports/) holds a Power BI semantic model and a four-page report on the Gold tables.

| Page | What it answers |
| --- | --- |
| Member Trading | Store sales by day, split by member bucket |
| Stores & Regions | The same split for each store, which add back to the total |
| Skincare Offer | What one offer sold, and how much of it can be tied to members |
| Finance Reconciliation | Each step from the warehouse figure to the Finance figure |

To change the report, edit `make_report.py` and run it again. Publish with `deploy_to_fabric.py`.

## Run it

The contracts need no platform: LakeLogic reads, checks and explains them as they are. To build the tables, use one of the optional examples below. The Databricks one is the one that has been run end to end; the Fabric one has not.

### On Databricks

You need a signed-in Databricks CLI, Unity Catalog, and permission to create catalogs. Storage is the metastore's own unless you set `catalog_storage_root` in [`databricks.yml`](platform/databricks/databricks.yml).

```bash
cd platform/databricks
./deploy.sh dev
```

On Windows PowerShell, use `.\deploy.ps1 -Target dev`.

Then run **`pl_data_00_mesh_orchestrator`** in Databricks Workflows. It creates the catalogs, seeds each system's landing folder with sample rows made from its Bronze contract, then runs every system in dependency order.

Running it uses paid compute. No live source credentials are needed.

### Realistic data

The orchestrator's seed makes plain sample rows. The retail generator adds the planted problems and the expected figures:

```bash
cd scripts/retail_data
python -m generators.generate --scale small --out ../../data
python -m pytest tests -q
```

The same seed makes the same files. `data/manifest.json` lists each planted problem and the figures to expect. Copy each
`data/landing/<domain>/<system>/<table>/` folder into `/Volumes/lakewell_retail_dev_<domain>/files/landing/<system>/<table>/`,
then run the orchestrator with seeding off.

### See a fix arrive

Store ST09 issued cards that never reached the CRM, so its members look as if they shop less. Land the approved mapping and
rebuild the two products that read it:

```bash
databricks fs cp data/replay/members/crm/crm_card_mapping/y_2026/m_11/d_25/h_09/approved_2026-11-25.csv \
  dbfs:/Volumes/lakewell_retail_dev_members/files/landing/crm/crm_card_mapping/y_2026/m_11/d_25/h_09/approved_2026-11-25.csv
cd platform/databricks
databricks bundle run members_crm -t dev
databricks bundle run sales_pos -t dev --params run_bronze=false,run_silver=false,reset_layers=gold
```

ST09 rises from 39.8% to 54.9% matched, and unresolved sales fall from ฿124,675.70 to ฿865.42. Store net sales stay at
฿10,003,162.64. The [business case](docs/business-case.md) tells the story around it.

### Check it without a platform

```bash
python platform/scripts/validate_release.py
```

## Verify a run

A finished job is not proof. Check accepted and rejected rows in each domain's `quarantine` tables, run status and quality results in the `lakelogic` tables, and freshness and row counts from the service level job.

## Limits

- On the generator's data, the CRM, till, online, product and warehouse systems have run from start to finish on Databricks, and member sales and the reconciliation matched the expected figures exactly.
- Stock and supplier systems have run on plain sample rows only. Supplier delivery notes did not complete in that run.
- The Shared products (store trading, stock cover, member 360) have not run on Databricks yet.
- Online orders carry no member key. Member 360 links them by matching on email.
- Synthetic tests do not prove production performance, security or financial correctness.
- Separate catalogs and declared owners do not create team permissions. Set those yourself.
- The retention and erasure jobs do not make you compliant with any law.
- Do not run reset pipelines against production tables.

## Documentation

| Read | For |
| --- | --- |
| [Business case](docs/business-case.md) | The problem, who owns what, the concepts and a story you can present |
| [Architecture reference](docs/architecture-reference.md) | Layout, run order, naming and adding a source system |
| [Data product walkthrough](docs/data-product-walkthrough.md) | One product from source to SQL |
| [Blueprint design](docs/blueprint.md) | The design this repository was built from |

This repository is [Apache 2.0 licensed](LICENSE); retain the required notices when reusing it.
