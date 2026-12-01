# SQL Trainer

[![SQL tests](https://github.com/A160LKN/sql-trainer/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/A160LKN/sql-trainer/actions/workflows/tests.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[RU](README.md)

An SQL trainer for testers: a sample online-shop database, 15 tasks and automated tests that check your solutions. Task statements are in Russian.

## About

- **Purpose:** An SQL trainer for testers with automatic checking.
- **Problem it solves:** SQL for data checks is best practised on realistic tasks with instant result checking.
- **Who it is for:** Testers learning SQL.
- **Status:** Complete.

## How it works

1. Read the statement in [`TASKS.md`](TASKS.md).
2. Write your query in `solutions/task_XX.sql`.
3. Run `pytest` — the test runs your query on a fresh database and compares the result with the reference.

Unsolved tasks are skipped (`SKIPPED`), correct ones pass (`PASSED`), wrong ones fail (`FAILED`) with a hint showing what was expected and what you got.

## What's inside

**Database** (`db/`): customers, products, orders and order items. The data contains **deliberately hidden defects** — duplicate emails, an order from a non-existent customer, an order without items, a product with a zero price. You find them with queries, as you would when checking data on a real project.

**Task topics:**
- `SELECT`, `WHERE`, `ORDER BY`, `BETWEEN`, `LIMIT`;
- aggregates `COUNT`, `SUM`, `AVG`, `GROUP BY`, `HAVING`;
- `JOIN` and `LEFT JOIN` across two, three and four tables;
- finding orphaned records (`LEFT JOIN ... WHERE ... IS NULL`);
- subqueries.

## Running

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# check solutions
pytest

# a single task
pytest -k task_05

# run any query and print the result as a table
python sql.py "SELECT * FROM orders"
python sql.py solutions/task_05.sql
```

The database is recreated in memory on every run, so you cannot break it — feel free to try `DELETE` and `UPDATE`.

## Structure

```
├── db
│   ├── schema.sql          — tables
│   └── seed.sql            — test data with defects
├── solutions/task_XX.sql   — your solutions go here
├── answers/task_XX.sql     — reference solutions
├── tests/test_solutions.py — compares solutions with the reference
├── sql.py                  — runs any query
└── TASKS.md                — task statements
```

## Authorship and license

© 2026 Aibol Kazbayev. The source code is available under the MIT License ([LICENSE](LICENSE)): you may use, modify and distribute it provided the copyright notice is kept. The project name and visual identity are not licensed.

Questions and suggestions — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Vulnerabilities — see the [security policy](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
