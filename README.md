<div align="center">

<img src="assets/zomato-logo.svg" alt="Zomato" width="360" />

# Zomato Base

**Cloud-based, Android-first point-of-sale system for restaurants · Zomato · 2015–2016**

*My first role out of university: backend owner on a 0→1 product that reached 100+ outlets in about ten months.*

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white&style=flat-square)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white&style=flat-square)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white&style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white&style=flat-square)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vue.js&logoColor=white&style=flat-square)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white&style=flat-square)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white&style=flat-square)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white&style=flat-square)

</div>

![100+ outlets live; 10 months to scale; 35 outlets in 10 cities; sole owner of the backend](assets/stats.svg)

![Product ecosystem: the outlet POS app and the HQ web portal send requests through AWS API Gateway to the Laravel POS backend and the Django analytics service, backed by MySQL, S3, the Zomato delivery platform and an email/SMS gateway](diagrams/01-product-ecosystem.svg)

> This is a retrospective of work done at Zomato. The source code is proprietary and is not in this repository; the diagrams were redrawn from memory in 2026.

## What it was

In 2015 most restaurant POS software in India was on-premise and offline. Chain owners had no live view across outlets, inventory and tax reconciliation ran on spreadsheets, and Zomato delivery orders had to be re-typed into the till.

Zomato Base replaced that with three pieces sharing one cloud backend:

- **Outlet:** an Android POS app on Samsung tablets and Posiflex terminals, with kitchen-ticket printers and Pine Labs card terminals. It kept working offline.
- **Chain HQ:** a Vue.js web portal for analytics, menus, bulk purchasing and outlet monitoring.
- **Backend:** two applications on AWS (EC2, S3, API Gateway) over multi-tenant MySQL. The POS service ran on **Laravel (PHP)**; the analytics dashboard ran on **Django (Python)**.

## Two stacks

The product ran on two backends, and I worked in both: Laravel and PHP for the POS service itself, Django and Python for the analytics dashboard.

![Stacks I worked across. POS service backend on Laravel and PHP: REST APIs for the Android POS app, orders, menus, inventory, CRM, payments, billing and tax, multi-tenant MySQL schema. Analytics dashboard on Django and Python: reports and dashboards for chain HQ, Apriori basket analysis, regression demand forecasting. Around them: Android, Vue.js, MySQL, AWS, Jenkins, GitHub](assets/stacks.svg)

## What I built

| Area | What I did | Role |
|---|---|---|
| **Database architecture** | Multi-tenant schema with a separate table namespace per restaurant chain: orders, menus, inventory, customers, payments, audit logs. | Sole owner |
| **POS backend stack** | Bootstrapped the Laravel project: structure, per-environment settings, middleware, auth, logging, error handling. | Sole owner |
| **Payments, billing & tax** | Pine Labs integration, VAT + service tax with item-level rules, invoices, email/SMS receipts, reconciliation. | Sole owner |
| **Data science** | Apriori basket analysis and regression demand forecasting in Python (below). | Sole owner |
| **REST APIs** | Every Laravel API used by the Android app and the web portal, with contracts agreed with the Android and product teams. | Primary owner |
| **Inventory** | Stock tracking, wastage logging, reorder alerts, and recipe-based auto-deduction on each sale. | Primary owner |
| **Analytics & reporting** | The Django dashboard: outlet views, sales trends, inventory and customer reports, chain-level rollups. | Primary owner |
| **CRM, DevOps & AWS** | Customer profile and loyalty services; EC2, S3, API Gateway setup and the Jenkins pipeline. | Contributor |

## Architecture

**Backend:** clients come through API Gateway into two applications, the Laravel POS service and the Django analytics app, backed by MySQL and S3.

![Backend architecture: Android POS app and web portal call API Gateway, which routes to the Laravel POS service (auth middleware and six modules) and the Django analytics app (reports, forecast, Apriori), over MySQL and S3](diagrams/02-backend-structure.svg)

**Multi-tenant database:** each chain gets its own table namespace, resolved from its API key. No cross-tenant foreign keys.

![Multi-tenant database: a tenant router maps each API key to a per-chain table namespace, with a small shared schema](diagrams/03-multi-tenant-database.svg)

**CI/CD pipeline:** GitHub pull request → Jenkins tests and builds → staging → manual QA gate → production, plus Android APK builds.

![CI/CD pipeline: pull request, Jenkins tests and builds, staging, manual QA gate, production, and APK distribution](diagrams/04-devops-ci-cd.svg)

The diagrams are animated SVGs. Editable Excalidraw versions of the four architecture diagrams are in [`diagrams/`](diagrams/).

## Data science

**Basket analysis (Apriori).** I mined order history for items bought together, scored by support, confidence and lift. At The Beer Cafe, a brand built around beer, the highest-lift pairing was **Old Monk Rum → Stadium Style Nachos**. The chain built a combo promotion around it, and every client chain could see its own top pairings in the portal.

**Demand forecasting (regression).** A per-item model predicted sales 7–14 days ahead from day of week, week of year, sales trend and promotion flags. The forecast fed the inventory reorder planner, so managers got recommended purchase quantities and ordered less waste.

## Hard problems

| Problem | How it was handled |
|---|---|
| **Unreliable restaurant internet** | The app queued transactions in local SQLite and synced on reconnect; the server resolved conflicts and duplicates. |
| **Tenant data isolation** | Per-chain table namespaces, with tenant identity enforced in API middleware. |
| **India's 2015 tax rules** | VAT + service tax varied by state and by item, so rules were stored per outlet and computed server-side at order finalisation, with an itemised breakdown on the receipt. |
| **Card terminal integration** | An abstraction layer over the Pine Labs SDK kept business logic independent of the payment method. |
| **0 to 100 outlets, each with its own menu** | Templated onboarding, bulk menu import, and remote configuration push from HQ, so new outlets needed no site visit. |
| **No history for new clients** | Insights appeared only past a minimum transaction volume; new outlets fell back to category-level aggregates. |

## Timeline

| When | What |
|---|---|
| Apr 2015 | Zomato acquires MapleGraph / MaplePOS as the seed for the product; team formed. |
| May–Aug 2015 | Core build: schema, Laravel POS backend, REST APIs, Pine Labs integration, web portal v1. |
| Sep–Oct 2015 | QA and pilot at Chai Thela. |
| Nov 2015 – Feb 2016 | Staged rollout: Moti Mahal live, 100+ outlets reached. |
| 4 Apr 2016 | Public launch with The Beer Cafe: 35 outlets in 10 cities. |

Month boundaries are approximate, reconstructed from press records and memory.

## Press

![Headlines from Reuters, YourStory, Economic Times, Firstpost and MediaNama covering the MaplePOS acquisition and the Zomato Base launch, 2015 to 2016](assets/press.gif)

> *"Zomato Base aims to drive deeper engagement, greater business intelligence, and enable restaurants to offer more personalised experiences to their customers."*
> — Pankaj Chaddah, Co-Founder, Zomato (Firstpost, April 2016)

- [Zomato launches Zomato Base, cloud-based POS for restaurants](https://www.firstpost.com/business/zomato-launches-zomato-base-cloud-based-pos-for-restaurants-2710702.html) · Firstpost, Apr 2016
- [Zomato launches Android-based point of sale solution](https://www.medianama.com/2016/04/223-zomato-base-launch/) · MediaNama, Apr 2016
- [Zomato to launch marketplace for food solutions](https://retail.economictimes.indiatimes.com/news/food-entertainment/food-services/zomato-to-launch-marketplace-for-food-solutions/49054232) · Economic Times, Sep 2015
- [Zomato acquires 4 year old Delhi based startup MapleGraph, launches Zomato Base](https://yourstory.com/2015/04/zomato-acquires-maplegraph-launches-zomato-base) · YourStory, Apr 2015
- [Indian dining app Zomato moves beyond reviews with Maple deal](https://www.yahoo.com/news/indian-dining-app-zomato-moves-110621559.html) · Reuters, Apr 2015
