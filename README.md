# 🏅 Employee Selection Decision Support System (DSS)

**A web-based decision support system that ranks employees objectively using four Multi-Criteria Decision Making (MCDM) methods — SAW, WP, TOPSIS and MULTIMOORA — and compares their results side by side.**

![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white) ![Domain](https://img.shields.io/badge/domain-HR%20%7C%20Decision%20Support-0f766e)

---

## 🎯 Business problem

Choosing the "best employee" is often subjective and hard to defend. HR needs a **transparent, criteria-based ranking** that managers can audit and that does not depend on a single scoring method.

## ✅ What the system does

| Capability | Description |
|---|---|
| **Master data** | Manage alternatives (employees), criteria, criteria weights and rating scales (CRUD forms) |
| **Decision matrix** | Input each employee's score per criterion |
| **4 ranking methods** | SAW (Simple Additive Weighting), WP (Weighted Product), TOPSIS, MULTIMOORA |
| **Step-by-step results** | Shows every intermediate step (normalisation, weighting, ideal solutions, preference values) so the ranking is explainable |
| **Method comparison** | Final ranking of each method side by side to check consistency |

## 🧠 Analyst highlights

- **Calculations live in SQL views** (`vnormalisasi`, `topsis_terbobot`, `wp_nilaiv`, `multimoora_*`, `vrangking`, …) — business logic is in the database layer and can be reused by any reporting tool.
- **Explainability by design** — each method exposes its intermediate tables, which is what stakeholders ask for when a ranking is challenged.
- **Requirements → data model → working system** — the typical Business/Systems Analyst lifecycle, end to end.

## 🗂️ Structure

```
├── index.php        # Method comparison page
├── config.php       # Database connection (local XAMPP defaults)
├── Form/            # Input forms: alternatives, criteria, weights, scale, matrix
├── Insert/          # Insert handlers
├── Select/          # Data tables
├── Result/          # SAW, WP and TOPSIS step-by-step results
└── Multimora/       # MULTIMOORA steps
```

## ▶️ Run locally

1. Install XAMPP (PHP + MySQL) and copy this folder into `htdocs/`.
2. Create database `dss_pegawaiterbaik` and import the tables/views.
3. Adjust credentials in `config.php` if needed, then open `http://localhost/<folder>/`.

---
*Built during my Informatics Engineering studies.*
