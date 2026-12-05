# Responsible Cloud–Fog–Edge Deployment for a Lakehouse Data Warehouse

M2 HSIM, Big Data Storage and Management (IAE Lyon 3). Group assignment, December 2026.

Group: Nicolas Canale, Victor Delouzillières, Anna Gudin, Mejine Jeudy, Ilhem Kaabeche

## What's in this repository

| File | Content |
|---|---|
| `Report - Responsible Cloud-Fog-Edge Deployment.pdf` | The written report (6 pages, Parts 1 to 5) |
| `cloud_fog_edge_lakehouse_tourism_star_GROUP.ipynb` | The course notebook with our additions, already executed |
| `video/` | Our 5-minute video |
| `Video script.md` | What we say in the video |

Public gist of the notebook: https://gist.github.com/ilhemkaabeche-cell/25cf1435515afaad3c2279d4b6efa34b. To run it, open the gist and click "Open in Colab", or upload the `.ipynb` file to Google Colab.

## What we added to the notebook

The first part of the notebook is the teacher's version, unchanged. After it, we:

- explain which OLAP queries need the cloud and which can run on a fog node, and what a daily grain would do to the volume;
- classify the four workloads (latency, volume, privacy) for Part 1;
- compare the notebook's prices with AWS list prices for Paris;
- add the fog servers to the cost and CO₂ model (hardware, electricity, maintenance, manufacturing), since the original model leaves them out;
- add our own scenario C, "Sovereign hybrid, lean core", and compare it with A and B;
- test two variations: Scenario A in a greener region, and dashboards with twice as many users;
- add a responsibility score that also looks at consent, opt-out, audit logs, local analysis and jurisdiction.

## Main results (synthetic data, per month)

| | A – Cloud-centric | B – Hybrid | C – Our design |
|---|---|---|---|
| Total cost with fog (USD) | 1,998 | 1,594 | 1,000 |
| Total CO₂ with fog (kg) | 369 | 261 | 86 |
| Responsibility score (0–5) | 0.96 | 3.66 | 4.97 |

We recommend Scenario C: a small sovereign cloud core with one fog node per country.
