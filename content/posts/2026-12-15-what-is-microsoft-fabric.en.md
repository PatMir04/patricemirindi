---
title: "What is Microsoft Fabric? The map before the tools"
slug: "what-is-microsoft-fabric"
lang: "en"
date: "2026-12-15"
summary: "Month-end reporting usually means the same numbers copied between spreadsheets, a Power BI file and a pipeline nobody owns any more. Microsoft Fabric replaces that patchwork with one platform: seven workloads sharing one lake, OneLake, and one pool of capacity — so the data is copied once, governed once, and reported from the same source."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "OneLake", "Power BI", "Data Pipelines"]
sources: [{"title": "What is Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview"}]
published: true
review_ok: []
---

Picture a month-end reporting cycle in a small programme team. The indicator data lives in a survey export, the finance figures in a spreadsheet, and the dashboard in a Power BI file that someone built two years ago. Between them sits a pipeline that nobody quite owns any more. Every month, someone — usually the same person — copies, reconciles and re-checks the same numbers, and the meeting that follows is spent arguing about which version is right instead of deciding anything.

Microsoft Fabric exists for exactly that situation. It is the platform I now use to replace the patchwork with a single chain, and this series walks through it one concept at a time, in the order you would actually meet each piece.

## One platform, one copy of the data

Microsoft Fabric is an analytics platform delivered as software as a service: ingestion, transformation, real-time processing, analysis and reporting in one environment, with no separate infrastructure to provision per tool ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/fundamentals/microsoft-fabric-overview)). The idea is simple enough to say in one sentence: instead of buying a lake, a warehouse, an integration tool and a BI tool and wiring them together yourself, you get one platform where they all read from the same place.

That place is called **OneLake**. It is a single, logical data lake for the whole organisation — Microsoft compares it to OneDrive for files — built on Azure Data Lake Storage, and every Fabric workload stores and accesses data through it. The practical consequence is the one that matters: a dataset is stored once, in the open Delta Lake format, and the engineering, warehouse, science and reporting tools all work on that same copy instead of each keeping their own. No more exporting a table from one system so another system can import it, and no more wondering which copy is current.

The other half of the unification is compute. The workloads share one pool of capacity rather than each having its own bill and its own sizing. You still have to watch what that capacity is doing — a point the tips section below comes back to — but you stop paying the tax of running five half-empty systems.

## The map: the workloads, in plain language

Fabric organises its tools by role. There are seven workloads, and you do not need all of them on day one:

- **Power BI** — where the data becomes reports and dashboards for the people who decide. Its Fabric-specific trick is Direct Lake: a report can read Delta tables in OneLake directly, without a separate import refresh step.
- **Data Factory** — the integration workload: it brings data in from more than 200 native connectors, with pipelines to orchestrate the steps and Dataflows Gen2 for Power Query transformations.
- **Data Engineering** — Apache Spark notebooks and jobs for large-scale, code-first transformation, writing Delta tables that the other workloads can use immediately.
- **Data Warehouse** — a fully managed SQL warehouse that separates compute from storage and stores its data natively in Delta Lake format, for teams that think in T-SQL.
- **Data Science** — building, deploying and operating machine learning models directly on OneLake data, with experiment tracking and a model registry.
- **Real-Time Intelligence** — data in motion: sensor readings, logs, clickstreams and event streams, analysed as they arrive.
- **Databases** — transactional databases inside Fabric, with mirroring that continuously replicates data from systems such as Azure SQL Database, Cosmos DB, Databricks and Snowflake into OneLake.

Two features deserve a mention even in a first article, because they change how you plan. **Shortcuts** let OneLake point at data that lives elsewhere — an Azure storage account, Amazon S3, Google Cloud Storage — and query it in place, without copying it. And **mirroring** keeps a source system replicated into OneLake near real time, again without building a pipeline by hand. Both exist so that "bring the data into Fabric" does not always mean "copy the data into Fabric".

## How the pieces fit together

For the reporting chain this series is about, the flow is the same one I described when I mapped my own skills: sources, then an automated pipeline, then a model, then a dashboard.

A concrete version: survey and programme data, plus operational data such as Dynamics 365 Finance & Operations figures linked into Fabric, land in a **lakehouse** — a collection of files, folders and Delta tables that acts as a database over the lake. A Data Factory pipeline, or a Dataflows Gen2 flow, ingests and transforms them on a schedule. The cleaned tables feed a **semantic model** — the single place where each indicator is defined once, so two teams given the same data produce the same number. And Power BI reports read that model, in Direct Lake mode where it fits, so the month-end numbers update without anyone re-exporting a file.

That is the whole series in one paragraph. Every article after this one takes one piece of it — workspaces, lakehouses, pipelines, Dataflows Gen2, notebooks, semantic models, deployment, governance — and makes it usable on its own.

## Try it yourself: a first lakehouse in an afternoon

You do not need an Azure account to try Fabric, and a trial workspace is enough to learn the shape of it. Here is the smallest useful exercise:

1. **Start a trial and create a workspace.** The workspace is the container everything lives in — Part 2 covers it properly, so for now just create one and give it a plain name, such as `fabric-learning`.
2. **Create a lakehouse inside it.** This is the item that holds your files and Delta tables, and it comes with a SQL endpoint you can query.
3. **Load a real file.** Take a small programme extract you already know — an indicator table, a list of activities — and upload the CSV into the lakehouse Files area. Small and familiar beats big and impressive: you want to recognise wrong numbers when you see them.
4. **Turn it into a table.** Load the file to a Delta table, then open the SQL endpoint and run a quick `SELECT` with a count and a couple of groupings. If the counts match the file, the plumbing works.
5. **Build a semantic model on the table.** Keep it to one subject and a handful of measures, and write each measure's definition down as you go — that definition is the product, not the visual.
6. **Build one report page from the model.** One chart that answers one question, such as progress against target by region. Then change a value in the source file, refresh the pipeline, and watch the report follow. That loop — change, refresh, report — is the feeling Fabric is selling.

## Five tips before you build anything serious

1. **Define the indicator before you build the pipeline.** The most expensive mistake in Fabric is automating a number nobody has agreed on. Write the definition — numerator, denominator, who counts — before a single connector is configured.
2. **One semantic model per subject, not one per report.** Ten reports on ten slightly different models is the old patchwork with a new logo. The model is where trust lives.
3. **Start small on capacity and watch it.** A trial is for learning the shape, not for production loads. Check what each run consumes before you schedule it daily.
4. **Keep the workspace tidy from the start.** One workspace per project or team, plain names, no test items in the production workspace. Part 2 goes into the detail.
5. **Put governance in on day one, lightly.** Roles on the workspace, sensitivity labels where the data warrants them, and the habit of checking who can see what — it is far cheaper than retrofitting it after the first sharing mistake.

None of this requires a large team or a large budget. A small programme team can run the whole chain — the same chain this series will build piece by piece — and the point of learning Fabric is not the tool itself. It is that the month-end meeting stops being about which copy of the numbers is right, and starts being about what the numbers mean.

In Part 2, the next piece of the map: **workspaces** — where everything lives, who can do what inside them, and how to organise a project so it survives the first handover.
