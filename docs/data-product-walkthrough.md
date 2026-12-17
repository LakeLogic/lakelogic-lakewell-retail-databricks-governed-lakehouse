# Follow a data product

[Back to the README](../README.md)

**How much of each store's sales can be tied to a member?**

The answer needs three domains: Sales holds the till, Members holds the cards and Products says what was sold. Each keeps its own contract. One Gold table joins them, and never drops a sale it cannot match.

## The steps

| Step | Contract | What to look at |
| --- | --- | --- |
| 1 | [`silver_pos_transaction`](../contracts/sales/pos/contracts/silver/silver_pos_transaction.yaml) | Each sale once, with the card scanned |
| 2 | [`silver_crm_card`](../contracts/members/crm/contracts/silver/silver_crm_card.yaml) | Every card, including replaced ones |
| 3 | [`silver_crm_member_match`](../contracts/members/crm/contracts/silver/silver_crm_member_match.yaml) | The written rule that says which CRM records are one person |
| 4 | [`gold_dim_member_card`](../contracts/members/crm/contracts/gold/gold_dim_member_card.yaml) | One row per card with the member it belongs to |
| 5 | [`gold_fact_member_sales_daily`](../contracts/sales/pos/contracts/gold/gold_fact_member_sales_daily.yaml) | The three buckets and the checks on them |

## Query the result

One row is: one day, store, category, offer flag, member bucket and staff flag.

```sql
SELECT store_code, member_bucket, SUM(net_sales_ex_vat) AS net_sales
FROM lakewell_retail_dev_sales.gold.gold_fact_member_sales_daily
WHERE NOT staff_sale
GROUP BY store_code, member_bucket
ORDER BY store_code, member_bucket;
```

Change the catalog name for your deployment. A finished run does not prove the figures: check row counts and the quarantine tables.

## Try a reviewed change

Open [`silver_crm_member_match`](../contracts/members/crm/contracts/silver/silver_crm_member_match.yaml). Two records are one member when the CRM merged them, or when the email matches, or the phone when there is no email. Remove the phone rule on a branch, run the Members and Sales pipelines in a demo environment, and compare how many members you count.

Make the change on a branch and open a pull request. With LakeLogic Platform you can ask for it in plain English; it still arrives as a pull request that a person reviews.
