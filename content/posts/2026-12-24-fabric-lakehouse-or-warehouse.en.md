---
title: "Lakehouse or Warehouse in Microsoft Fabric: how to choose, and when to use both"
slug: "fabric-lakehouse-or-warehouse"
lang: "en"
date: "2026-12-24"
summary: "Fabric offers two data stores that look almost identical in the SQL editor — a lakehouse and a warehouse — and both keep their data as Delta tables in OneLake. The choice is not about where the data lives; it is about who writes the transformations, whether you need multi-table transactions, and what shape your data arrives in. Three questions settle it, and the honest answer for many programme teams is both."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "Lakehouse", "Warehouse", "Delta Lake", "OneLake"]
sources: [{"title": "Warehouse and Lakehouse: A Decision Guide - Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/get-started/decision-guide-lakehouse-warehouse"}]
published: true
review_ok: []
---

Part 3 built the lakehouse: files become Delta tables, the SQL endpoint lets analysts query them, and the medallion layers keep raw, cleaned and business-ready data apart. Sooner or later a programme team hits the question Part 3 deferred, usually at the exact moment someone goes to create a new item and Fabric offers two very similar-sounding choices. A lakehouse and a warehouse both store data in Delta Lake format in OneLake, both share the same SQL engine, and both let you query with SQL — so which one do you pick?

The short answer is that the choice is not about where the data lives. It is about who writes the transformations, whether the work needs multi-table transactions, and what shape the data arrives in. Get those three questions right and the choice is usually obvious. Get them wrong and you spend the project fighting the tool you picked — writing Spark in a warehouse, or trying to run transactions through a read-only endpoint.

## The two candidates, in one paragraph each

The **warehouse** is an enterprise-scale relational warehouse on a data lake foundation, developed primarily with T-SQL ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/get-started/decision-guide-lakehouse-warehouse)). It stores data in OneLake in open Delta format, provides full multi-table ACID transactions, views, functions and stored procedures through the SQL engine, and manages its own workload with no compute or storage configuration to tune. It ingests data through the `COPY INTO` command, pipelines, dataflows and cross-database queries, and it can run cross-database queries across warehouses and lakehouses with no data duplication.

The **lakehouse** is a data architecture platform for storing, managing and analysing structured and unstructured data in a single location ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/get-started/decision-guide-lakehouse-warehouse)). It combines the scalability of a data lake with the querying capabilities of a warehouse: Delta Lake gives it ACID transactions, schema enforcement and time travel, shortcuts in OneLake give live access to external data without copying it, and it supports both Apache Spark and SQL access — data engineers work in notebooks while analysts query the same tables with T-SQL through the automatically generated, read-only SQL analytics endpoint.

Notice what the two descriptions share: Delta format, OneLake, SQL. The data is the same kind of data, in the same lake. That is why the choice feels confusing, and also why it is reversible in a way most platform choices are not — the same Delta tables can be read from either side, and a team that picks one can add the other later without migrating anything.

## Three questions that settle it

Microsoft Learn's decision guide reduces the choice to three questions, and they are worth answering in order, honestly, before creating anything.

**1. How do you want to develop?** If the transformation logic will be written in Apache Spark — Python, Scala, Spark SQL or R — use a lakehouse. If it will be written in T-SQL, use a warehouse. This is the question that matters most for a small team, because it is really a question about who is on the team. A team whose strongest skill is SQL will write better, safer transformations in a warehouse editor than in a notebook they do not enjoy opening. A team with a data engineer who thinks in PySpark will do the same work faster, and with fewer workarounds, in a lakehouse. Pick the tool your people already think in; the platform will not teach them a new language under deadline pressure.

**2. Do you need multi-table transactions?** If a write must update several tables together — all of it landing, or none of it — use a warehouse. If not, use a lakehouse. This is the question most teams skip, and it is the one that bites later. The classic programme case is a monthly load that replaces an indicator table and its audit table at the same time: if the first table updates and the second fails, the report and its audit trail disagree, and nobody can say which one is right. A warehouse gives you that all-or-nothing guarantee across tables in T-SQL. A lakehouse gives you ACID transactions on a single Delta table, not across several. If your loads are one table at a time, that is enough. If they are not, it is not — and no amount of careful code in Spark reproduces a real multi-table transaction.

**3. What type of data are you analysing?** Unstructured and structured data together — or you are not sure yet — use a lakehouse. Structured data only, use a warehouse. Programme data is rarely structured only: a survey export arrives as a CSV, the field photos as images, the interview notes as text, the satellite raster as something else entirely, and the clean relational tables only appear after the cleaning. A lakehouse holds all of that in one place, in Files and in Tables, and the messy part can stay messy until it is cleaned. A warehouse expects the data to arrive in a shape it can model. If you already know the shape — clean, relational, stable — the warehouse's modelling tools are the reward. If you do not, the lakehouse's tolerance is.

Three answers pointing the same way is a decision. Mixed answers are information too: they usually mean the work splits into two stages, which is where the "use both" pattern comes in, below.

## The comparison that actually matters

The full comparison in Learn's guide is long, but the rows that change a decision are these:

|  | Warehouse | Lakehouse SQL endpoint |
| --- | --- | --- |
| **Primary capabilities** | ACID-compliant, full data warehousing with multi-table transaction support in T-SQL | Read-only, system-generated SQL analytics endpoint for T-SQL querying and serving |
| **Developer profile** | SQL developers or citizen developers | Data engineers or SQL developers |
| **Data loading** | T-SQL (`COPY INTO`, `INSERT`, `CREATE TABLE AS SELECT`), pipelines, dataflows | Apache Spark, pipelines, dataflows, shortcuts |
| **Delta tables** | Reads and writes Delta tables | Reads Delta tables only |
| **T-SQL capabilities** | Full DQL, DML and DDL, with full transaction support | Full DQL, no DML, limited DDL such as SQL views and table-valued functions |
| **Recommended use** | Enterprise or departmental warehousing; structured analysis in T-SQL with tables, views, procedures and functions | Exploring and querying lakehouse Delta tables; staging and archival; medallion architecture; pairing with a warehouse for enterprise analytics |

Two rows deserve a pause, because they are where the confusion lives. First, the lakehouse SQL endpoint and a warehouse look alike in the SQL editor — same query window, same tables — but the endpoint is read-only. It does not support `INSERT`, `UPDATE` or `DELETE` against the lakehouse tables, and its T-SQL surface is limited to views, table-valued functions and queries. A team that builds a reporting process assuming it can write back through the endpoint discovers the limit at the worst moment: when the process is finished and the write fails. Second, a warehouse reads *and writes* Delta tables, so Spark users can read warehouse tables too. The two stores are not sealed boxes; they are two engines over the same lake.

## When the answer is both

For many programme teams, the honest answer is not one or the other — it is a lakehouse first, and a warehouse where the SQL work needs it. Learn's guide says as much: one recommended use of the lakehouse endpoint is "pairing with a warehouse for enterprise analytics". The pattern looks like this: land and clean in the lakehouse, where the messy data arrives and Spark does the heavy lifting — bronze and silver in the medallion layers from Part 3 — then expose the curated, business-ready gold tables to a warehouse, where the SQL-first team models them dimensionally, writes the stored procedures, and serves the governed reporting layer.

In programme terms: the survey export, the field photos and the raw files land in the lakehouse; the cleaned respondent-level table is silver; the indicator table — one row per indicator per region per period — is gold; and the warehouse holds the governed copy that the donor report reads, with the multi-table load that updates the indicator table and its audit table together. Each store does the job it is good at, and neither is asked to do the other's.

There is one discipline that makes this pattern work and one habit that breaks it. The discipline: one copy of the truth per layer. Gold exists once, and the warehouse reads it rather than keeping its own competing copy — cross-database queries exist precisely so you do not duplicate the data. The habit that breaks it: letting the warehouse grow its own shadow copies of bronze and silver, so that two versions of the same number exist again, and the month-end argument from Part 1 returns wearing a different badge.

## Try it yourself: decide in an afternoon

You do not need a workshop to make this choice. In the trial workspace from Part 2, with the small programme extract from Part 3:

1. **Answer the three questions on paper first.** Who writes the transformations — Spark or T-SQL? Does any load need to update several tables together? Does the data arrive structured only, or messy and mixed? Write the answers down; they are the decision record, and the next person to join the team should be able to read why the store was chosen.
2. **Create both items, side by side.** A lakehouse and a warehouse in the same workspace, from the same small CSV. Load the CSV into the lakehouse as a Delta table; load the same data into the warehouse with `COPY INTO` or `CREATE TABLE AS SELECT`. The point is not to benchmark them — it is to feel the difference in how each one wants to be worked with.
3. **Try the write each one forbids.** In the lakehouse, try to `UPDATE` a table through the SQL endpoint and watch it refuse — that is the read-only limit, learned in a minute instead of in production. In the warehouse, wrap an update to two tables in a single transaction and roll it back; watch both tables come back untouched. That is the guarantee you are buying.
4. **Try the query that crosses the boundary.** From the warehouse, query a lakehouse Delta table with a cross-database query. If it works, you have the "both" pattern in miniature: one lake, two engines, no copy.
5. **Choose, and write down what would change your mind.** "We chose the lakehouse because the data arrives messy and one person writes PySpark; we will revisit if a second SQL analyst joins and the monthly load needs multi-table transactions." A decision with its own reversal conditions written down is a decision the team can revisit without relitigating it.

## Five tips before you commit

1. **Choose by the team's skills, not by the feature list.** The strongest engine is the one your people can actually operate at 5 p.m. on the last day of the month. A warehouse in the hands of a Spark team is a filing cabinet; a lakehouse in the hands of a SQL team is a locked workshop.
2. **Do not confuse the SQL endpoint with a warehouse.** They look alike in the editor. One is read-only, with no DML and limited DDL. If your process needs to write data back in T-SQL, that is a warehouse — build one, instead of discovering the difference in production.
3. **Transactions are a requirement, not a preference.** If a load must update several tables together, say so before choosing. It is the one question whose answer cannot be worked around later.
4. **Keep one gold, not two.** If you use both stores, the curated tables exist once. The warehouse reads the lakehouse's gold through cross-database queries; it does not keep a competing copy. Two golds is the old patchwork again.
5. **Revisit the choice when the team changes.** A new SQL analyst, a new multi-table load, a new stream of unstructured data — any of these can flip the answer. The decision is not permanent, because the data never moves: it stays in OneLake, in Delta format, readable from either side.

A lakehouse and a warehouse are not rivals. They are two engines over the same lake, for two kinds of work, and the teams that get the most from Fabric are the ones that stop asking which is better and start asking which job each one should do.

In Part 5, the work moves: **pipelines** — copying and orchestrating data movement, so the lakehouse and the warehouse fill themselves on a schedule instead of by hand.
