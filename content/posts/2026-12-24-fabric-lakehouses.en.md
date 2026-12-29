---
title: "Lakehouses in Microsoft Fabric: Delta tables, files, and the SQL endpoint"
slug: "fabric-lakehouses"
lang: "en"
date: "2026-12-24"
summary: "A Fabric lakehouse is where the data actually lives: files of any kind in Files, managed Delta tables in Tables, and a read-only SQL endpoint that turns those tables into something an analyst can query — all on the same copy, with no export step in between."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "Lakehouse", "Delta Lake", "OneLake", "SQL"]
sources: [{"title": "What is a lakehouse? - Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview"}, {"title": "Lakehouse end-to-end scenario: overview and architecture", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-engineering/tutorial-lakehouse-introduction"}]
published: true
review_ok: []
---

Part 2 built the container — the workspace, its four roles, and the habit of one workspace per project. This article is about what goes inside it: the lakehouse, the item that holds the data itself. If the workspace is the shared folder with its own lock, the lakehouse is the filing cabinet inside it — and it is the piece where most programme teams first meet Fabric hands-on, because it is where a survey export stops being a file on someone's laptop and starts being a table a whole team can query.

## What a lakehouse is

A lakehouse in Fabric combines the scalability of a data lake with the querying capabilities of a warehouse: you store structured and unstructured data in a single location, manage it with Delta Lake, and analyse it with both Apache Spark and SQL — all without moving data between systems ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)). That sentence is the whole idea. A lake lets you store anything, cheaply, in any format. A warehouse lets you query structured tables with SQL. A lakehouse does both on the same copy of the data.

The practical consequence is the one this series keeps coming back to. In the old patchwork, the survey data lived in one system, the cleaned copy in another, and the reporting copy in a third — and the month-end argument was about which copy was current. In a lakehouse there is one copy, stored once in OneLake in the open Delta Lake format, and the engineering, warehouse, science and reporting tools all work on that same copy instead of each keeping their own.

Two kinds of people meet in a lakehouse, and that is by design. Data engineers work in notebooks with Spark — Python, Scala, SQL or R — to read, transform and write the data. Analysts query the same tables with T-SQL, without ever opening a notebook. Neither side has to export anything for the other.

## Two areas: Tables and Files

Open a lakehouse and you see two top-level folders, and the difference between them is the first thing to learn properly, because most early confusion in Fabric comes from putting data in the wrong one.

- **Tables** holds managed Delta tables. A Delta table is a folder of Parquet files plus a transaction log — the `_delta_log` — that records every change: which files were added, which were removed, what the schema is. That log is what buys you the warehouse behaviours on top of lake storage: ACID transactions, schema enforcement, and time travel, the ability to query a table as it was at an earlier version.
- **Files** holds everything else: raw CSVs, JSON, images, PDFs, Parquet files that have not been turned into tables. No schema is enforced here, and nothing in Files is visible to the SQL endpoint. Files is the loading dock; Tables is the organised floor.

When you place a file in the Tables folder, Fabric automatically validates it against the supported formats — currently Delta tables only — extracts the metadata (column names, data types, compression, partitioning) and registers the table in the metastore, so you can query it immediately with Spark SQL or T-SQL, without writing a `CREATE TABLE` statement by hand ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)).

The classic beginner mistake is the reverse: writing Delta files into a Files folder and then wondering why no table appears, or dropping a CSV into Tables and wondering why SQL cannot see it. The rule is short enough to pin to the wall: **if SQL needs to read it, it must be a Delta table in Tables. If it is a raw file, it lives in Files until it is converted.**

## The SQL endpoint: a warehouse view, read-only

Creating a lakehouse automatically generates a SQL analytics endpoint — a T-SQL surface over the Delta tables in Tables, with no separate warehouse to stand up ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)). Connect to it from the Fabric portal, from SQL Server Management Studio, or from Power BI, and query the tables with familiar SQL.

Three limits matter, and all three are by design:

1. **It is read-only, and it does not support the full T-SQL surface of a warehouse.** Use it for exploration, reporting and ad-hoc queries — not for writing data back. If you need to change the data, you do it through Spark, a pipeline or a dataflow, and the endpoint sees the result.
2. **Only Delta tables appear in it.** That includes Delta tables reached through shortcuts in OneLake, which are visible and queryable alongside locally stored tables. Parquet, CSV and other formats cannot be queried through this endpoint — if you do not see your table, convert it to Delta format first.
3. **No default semantic model is created automatically any more.** Since September 2025, creating a lakehouse no longer creates a default semantic model; you create the model yourself when you are ready to report on the tables. That is a small change with a useful effect: the model is a deliberate decision, with the indicator definitions written down, rather than something that appeared by accident.

The endpoint is also where the workspace roles from Part 2 show up in practice. A Viewer in the workspace can connect to the SQL endpoint and read the lakehouse data with T-SQL — read-only is not blind, as Part 2 warned. If the data itself must be restricted, that is governance, in Part 10, not a workspace role.

## How data gets in

There is no single right way to load a lakehouse; the choice depends on the source, the volume and who is doing the work. The options Fabric documents are: notebooks (Spark code), pipelines (the copy activity and other integration tools), Dataflows Gen2 (low-code, visual preparation), and shortcuts in OneLake — live, read-only references to data that lives elsewhere, including other tenants, without copying it ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)).

For a small programme team, the honest starting order is: upload a file by hand first, then automate the path that hurts. Load a small CSV you already know into Files, convert it to a Delta table in Tables, and query it through the SQL endpoint. Once that loop works — change a value in the source, reload, watch the query follow — then put a pipeline or a dataflow in front of it, on a schedule, so the loop runs without you.

## Organising the tables: bronze, silver, gold

A lakehouse with one table is a demo. A lakehouse with forty tables is a project, and it needs an organisation scheme before the fortieth table arrives. The scheme Fabric's own end-to-end tutorial uses is the medallion architecture: **bronze** for raw data as it landed, **silver** for validated and deduplicated data, and **gold** for highly refined, business-ready data ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/tutorial-lakehouse-introduction)).

In programme terms: bronze is the survey export exactly as it arrived, warts and all — never edited in place, so you can always re-derive everything from it. Silver is the same data cleaned: duplicates removed, codes standardised, dates parsed, one row per respondent. Gold is the tables the report actually reads: one row per indicator per region per period, with the indicator definition applied. Each layer is a Delta table in the same lakehouse, and each layer is derived from the one before it — so when a number is questioned, you can walk it back, layer by layer, to the raw file.

You do not need three lakehouses for this. One lakehouse, with the layers as tables (or as folders and schemas within it), is the small-team version. What matters is the discipline: bronze is never edited, silver is never reported from directly, and gold is the only layer the semantic model reads.

## Lakehouse or warehouse?

Part 4 takes this question properly, but the short version belongs here, because it decides whether a lakehouse is even the right item. Both share the same SQL engine and store data in Delta format on OneLake. The differences come down to your preferred tools, data types and workload patterns ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview)):

|  | Lakehouse | Warehouse |
| --- | --- | --- |
| **Primary development tool** | Apache Spark (Python, Scala, SQL, R) | T-SQL |
| **Data types** | Structured and unstructured | Structured |
| **Multi-table transactions** | No | Yes |
| **Best for** | Data engineering, data science, medallion architectures | BI reporting, dimensional modelling, SQL-first teams |

You can use both in the same workspace — for example, land and transform data in a lakehouse with Spark, then expose curated datasets to a warehouse for SQL-based reporting. For a programme team starting out, the lakehouse is usually the right first item: the data arrives messy, in files, and Spark plus the SQL endpoint covers both the cleaning and the querying.

## Try it yourself: a lakehouse in an afternoon

In the trial workspace from Part 2, with a small programme extract you already know — an indicator table, a list of activities:

1. **Create a lakehouse.** In the workspace, New item, then Lakehouse. Give it a plain project name, such as `programme-indicators`.
2. **Upload the raw file to Files.** Take the small CSV and upload it into the Files area. This is your bronze: do not edit it.
3. **Load it to a table.** In the lakehouse explorer, use Load to Tables to turn the CSV into a Delta table in Tables. Open the SQL endpoint and run a quick `SELECT` with a count and a couple of groupings. If the counts match the file, the plumbing works.
4. **Clean it into a second table.** In a notebook, or with a dataflow, read the bronze table, remove the duplicates, standardise the codes, and write the result as a silver table. Query both tables through the endpoint and compare the row counts — the difference is the cleaning, made visible.
5. **Build the gold table and the model.** Aggregate the silver table into one row per indicator per region per period, then create a semantic model on the gold table only, with each measure's definition written down as you go.
6. **Build one report page from the model.** One chart answering one question, such as progress against target by region. Then change a value in the source file, reload the layers, and watch the report follow.

## Five tips before you load anything serious

1. **Bronze is read-only, always.** The raw file as it arrived is your evidence. If you edit it, you can never prove what the original said — and in programme reporting, that proof is the product.
2. **If SQL cannot see it, check where it lives.** A file in Files is invisible to the endpoint, and a non-Delta file in Tables is too. Convert to Delta, in Tables, and it appears.
3. **Name tables by layer and subject, not by date.** `silver_survey_responses`, not `survey_final_v2`. A table name is documentation, and the next person reads the table list before they read anything else.
4. **Keep the small-files problem in mind.** Delta tables accumulate small files as data is appended; Fabric's lakehouse maintenance can rewrite them (OPTIMIZE) and remove files no longer needed (VACUUM), and a pipeline can run that maintenance on a schedule. You do not need it on day one — but know it exists before the tenth load, not after the hundredth.
5. **Do not report from silver.** The report reads gold, gold is derived from silver, silver from bronze. The day someone builds a dashboard directly on a half-cleaned table is the day two reports disagree and nobody can say why.

A lakehouse is not a database you migrate to; it is a place where files become tables, and tables become answers, on the same copy of the data. Get the two areas right, keep the layers honest, and the rest of the series — pipelines, dataflows, notebooks, semantic models — has somewhere solid to stand on.

In Part 4, the question this article deferred: **lakehouse or warehouse?** — how to choose, and when to use both.
