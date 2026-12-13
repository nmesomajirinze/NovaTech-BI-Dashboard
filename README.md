# NovaTech Revenue Intelligence Dashboard

A business intelligence dashboard built in Amazon Quick for an AWS course project with Udacity. It brings marketing, sales and customer support data for NovaTech, the company in the project scenario, into one view.

## Questions the dashboard answers

- Where do leads come from, and which campaigns pay back?
- Which regions, products and company sizes drive the sales pipeline?
- How heavy is the support load, and how quickly are tickets resolved?

## Data

| Source | Rows | What it holds |
|---|---|---|
| CRM deals | 499 | Opportunities, deal values, outcomes, loss reasons |
| Marketing campaigns | 2,240 | Leads, channels, spend, revenue, responses |
| Support tickets | 3,000 | Priority, product area, dates, sentiment |

The raw CSV files are not included in this repository.

## What I did

1. Loaded the three datasets into SPICE (Quick's in-memory engine) and corrected data types.
2. Added calculated fields, including days to close.
3. Left joined marketing and support data to CRM deals on account ID. All 85 CRM accounts matched.
4. Built three sheets with shared filters for sales region, account and funnel stage.
5. Set up a Topic with field descriptions and synonyms so questions can be asked in plain English.
6. Checked the AI assistant's answers against the data and the dashboard.

![Data model](images/data-model.png)

The join is one to many, so the combined table grows to 63,420 rows. Counts from it need to be distinct counts, and money totals should come from the source tables.

## Marketing funnel

![Marketing funnel](images/marketing-funnel.png)

- Partner Referral (807) and Organic Search (671) bring in the most leads.
- Direct Mail has the highest response rate (about 53%) despite the fewest leads.
- Campaign spend was $12.36M against $1.13M in attributed revenue, an overall ROI of about -91%.

| Campaign | ROI (total revenue against total spend) |
|---|---|
| NovaPulse Launch | -83.7% |
| Year-End Accelerator | -90.8% |
| Enterprise Expansion | -90.8% |
| Digital Retarget | -91.9% |
| Q3 Growth Sprint | -93.3% |
| NovaEdge Awareness | -97.7% |

Note: the ROI bar chart above shows the average of row-level ROI, which gives different figures. The table uses campaign totals.

## Sales pipeline

![Sales pipeline](images/sales-pipeline.png)

- Central wins about 70% of deals, compared with about 59% in the West and 58% in the East.
- NovaPulse accounts for about 78% of total deal value.

## Customer health

![Customer health](images/customer-health.png)

- 3,000 tickets, with average resolution between 1.8 and 2.0 days across all priorities.
- Critical tickets close only slightly faster than low priority ones.
- Notifications, Analytics Dashboard, Authentication and Mobile App generate the most tickets.

## What I would improve

- Calculate campaign ROI from totals instead of averaging row-level values.
- Order the funnel chart by stage, not by count.
- Rebuild the support load against deal value chart, which did not plot deal values correctly.

## Tools

Amazon Quick (analyses, Topics, chat), SPICE
