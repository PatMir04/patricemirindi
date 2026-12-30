---
title: "Dataflows Gen2 in Microsoft Fabric: Power Query transformations, and when to pick them over pipelines"
slug: "fabric-dataflows-gen2"
lang: "en"
date: "2026-12-30"
summary: "A Dataflow Gen2 is Power Query in the cloud: connect to hundreds of sources, clean and reshape the data in a visual canvas with no code, and land the result as a Delta table in OneLake — or in a warehouse, a SQL database or a SharePoint file. This article covers the canvas, the destinations, refresh and scheduling, and the decision that matters most: dataflow, pipeline, or notebook."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "Data Factory", "Dataflows Gen2", "Power Query", "ETL"]
sources: [{"title": "Differences between Dataflow Gen1 and Dataflow Gen2 - Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-factory/dataflows-gen2-overview"}, {"title": "Understand Dataflows Gen2 in Microsoft Fabric - Training", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/training/modules/use-dataflow-gen-2-fabric/2-dataflows-gen-2"}, {"title": "Load and transform data with Dataflow Gen2", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/training/modules/load-data-into-microsoft-fabric-data-warehouse/5-load-data-using-dataflow"}]
published: true
review_ok: []
---

Part 5 built the pipeline: the movement of data, scheduled and monitored, with the load running only when the copy succeeded. But a pipeline mostly moves data — it does not clean it. Sooner or later the programme team hits the step the pipeline keeps deferring: the survey export has the region names spelled three different ways, the dates arrive in two formats, the partner file has a column that changes its name every month, and the indicator needs a join, a filter and a pivot before it is anything a report can read. Somebody has to do that cleaning, and doing it in a spreadsheet every month is exactly the manual habit the series has been replacing. A Dataflow Gen2 is Fabric's answer to that step: the cleaning itself, done once, in a visual canvas, and then re-run on a schedule.

## What a dataflow is

Dataflows are a cloud-based tool that helps you prepare and transform data without writing code ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/dataflows-gen2-overview)). They provide a low-code interface for ingesting data from hundreds of data sources, transforming it using 300+ data transformations, and loading the resulting data into multiple destinations. Think of them as your personal data assistant that can connect to hundreds of different data sources, clean up messy data, and deliver it exactly where you need it — that is Learn's own description, and it is accurate.

The engine underneath is Power Query, the same transformation experience people already know from Excel and Power BI. A dataflow is Power Query that lives outside any single report: you connect to a source, apply transformations step by step in a visual editor, and the result is a table that other things can read — a lakehouse table, a warehouse table, a semantic model. The steps are saved as a recipe, not as a one-off edit, so the same cleaning runs again next month on the new file, with no one re-doing it by hand.

That reusability is the point. A transformation written inside one Power BI report helps one report. The same transformation written as a dataflow can feed several reports, a notebook and a warehouse table from one definition — and when the source file changes its column name again, you fix it in one place instead of in every report that copied the logic.

## Gen1 and Gen2: which one, and why it matters

There are two generations, and the distinction matters because a team inheriting an old workspace will meet both. Dataflow Gen2 is the newer, more powerful version that works alongside the original Power BI Dataflow, now called Gen1 ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/dataflows-gen2-overview)). It is built on the familiar Power Query experience available across Excel, Power BI, Power Platform and Dynamics 365, and it provides enhanced features, better performance and fast copy capabilities to quickly ingest and transform data. If you are starting fresh, Learn recommends Gen2.

The differences that change a decision are these:

- **Where the result lands.** Gen1 stores transformed data in its own internal storage, which you can access through the Dataflow connector. Gen2 can send the data to a destination of your choosing — a lakehouse table, a warehouse, a SQL database, a SharePoint file — and different queries inside one dataflow can go to different destinations.
- **Authoring.** Gen2 has autosave, so your work is saved as you go, and publishing runs background validations instead of making you wait for every check before moving on. A draft is not live until you publish it.
- **Performance.** Gen2 uses Fabric SQL compute engines to handle large amounts of data, and it creates staging lakehouse and warehouse items in the workspace to store and access data during processing. Those staging items — you may see names like DataflowsStagingLakehouse — are internal; they are not intended for direct interaction, and you can safely disregard them.
- **Monitoring and pipelines.** Gen2 integrates with the Monitoring Hub and an improved refresh-history experience, and it works as an activity inside a pipeline, so a pipeline can run a dataflow as one step of a larger workflow.

One more change is recent enough to catch people out: as of April 2026, the option to create new Dataflow Gen2 items without CI/CD and Git integration support — previously known as Dataflow Gen2 Classic — is no longer available. All new Dataflow Gen2 items are now created with CI/CD and Git integration support by default. Existing classic dataflows continue to work, and can be converted with the Save As feature. If you follow a tutorial that shows a "classic" creation path, that path no longer exists for new items.

## The canvas: get data, transform, choose a destination

Creating a dataflow starts in the workspace: **+ New item**, then **Dataflow Gen2**. The canvas that opens has four parts worth learning by name, because every cleaning job moves through them in the same order.

**1. Get data.** Select **Get data** to choose a data source. You can connect to databases, cloud storage, files, and many other sources ([Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/load-data-into-microsoft-fabric-data-warehouse/5-load-data-using-dataflow)). Common sources for a programme team are the obvious ones — Excel and CSV files, SharePoint, SQL databases — and the less obvious ones that save the most time: SaaS applications such as Salesforce or Dynamics 365, and APIs. Each source you connect to becomes a *query* in the Queries pane.

**2. Transform, step by step.** The Power Query ribbon offers the transformations: filter and sort rows, merge and append queries, split columns, replace values, remove duplicates, add, rename, reorder or delete columns, pivot and unpivot, rank, and choose the top or bottom N. Each transformation you apply appears as a step in the Applied Steps list in the Query Settings pane, and the Data Preview pane shows a subset of the data so you can see what each step does before you commit to it. The Diagram view shows how the queries connect to each other.

That step list is the whole discipline of a dataflow. Because every transformation is a recorded step, the cleaning is inspectable: the next person to open the dataflow can read, in order, what was filtered, what was renamed, what was joined and why. A spreadsheet edit leaves no such record. A dataflow's Applied Steps list *is* the documentation, and it is generated by doing the work, not written afterwards.

**3. Choose a destination — per query.** Once the data is transformed, add a destination to send it to storage. On the Query settings panel, select **+** next to **Data destination**. Destinations currently supported include Azure SQL Database, Azure Data Explorer (Kusto), Azure Data Lake Storage Gen2, Fabric Lakehouse Tables, Fabric Lakehouse Files, Fabric Warehouse, Fabric KQL database, Fabric SQL database, SharePoint Files and Snowflake, plus Amazon S3 and Google BigQuery in preview and PostgreSQL ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/dataflows-gen2-overview)). A single dataflow can load different queries to different destinations — the cleaned respondent table to the lakehouse, the reference list to a SharePoint file for the field team.

For a Fabric Warehouse destination you choose between two update methods: **Append**, which adds new rows to an existing table — the right choice for accumulating data over time, like daily transaction logs — or **Replace**, which replaces the entire table contents on each run — the right choice for reference data that is fully refreshed, like a product catalogue. Append is the only update method supported for KQL database and Azure Data Explorer destinations.

**4. Publish.** Dataflow Gen2 automatically saves your work as a draft while you build, but changes only take effect when you publish. That distinction is worth respecting: a draft is a safe place to experiment, and publishing is the moment the new logic starts affecting the tables downstream. Publish deliberately, after checking the preview — not as a reflex at the end of the session.

Copilot is built into the canvas as well. It can generate Power Query transformation steps from plain-language instructions — "only keep European customers", "count the total number of employees by City" — create sample data for testing, and undo operations. Treat it as a fast way to draft steps, not as a substitute for reading the Applied Steps list afterwards: a Copilot step you have not read is a transformation you do not own.

## Refresh, scheduling, and the pipeline connection

A dataflow that runs once is a cleaning job. A dataflow that refreshes on a schedule is a process. Dataflows can be run manually, on a refresh schedule, or as part of a data pipeline orchestration ([Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/use-dataflow-gen-2-fabric/2-dataflows-gen-2)). Gen2 supports refreshing only the changed data, and the refresh history in the Monitoring Hub shows the status and performance of each refresh, so a failed or slow refresh is visible instead of silent.

The pipeline connection is where Parts 5 and 6 meet. A dataflow on its own transforms data; a pipeline orchestrates it. Add a Dataflow Gen2 activity to a pipeline and the pipeline can run the dataflow as one step — copy the file in first, run the dataflow to clean it, load the result, notify the team — on the same schedule, with the same run history and audit trail Part 5 described. Or run the pattern the other way round, as an ELT process: create a Dataflow Gen2 first to extract and transform, load into a lakehouse, and let a pipeline carry the result onward. Either way, the division of labour is the same: the dataflow owns the *cleaning*, the pipeline owns the *when and in what order*.

Two honest limits belong here, from Learn's own training material. Dataflows are not a replacement for a data warehouse — they prepare data, they do not govern it. And row-level security is not supported in dataflows; if the data itself must be restricted by who is looking, that is governance work, not a dataflow setting. A dataflow also requires a Fabric capacity workspace — a Fabric capacity, a Fabric trial capacity, or a Power BI Premium capacity. That is a real constraint for a small team on a trial: the trial workspace from Part 2 qualifies, but a plain Pro workspace does not.

## When to pick a dataflow — and when not to

Fabric now offers three ways to transform data, and the choice between them is the decision this article exists to settle. The honest version, in one table:

|  | Dataflow Gen2 | Pipeline activity | Notebook / Spark |
| --- | --- | --- | --- |
| **Best when** | The cleaning is the work, and the team thinks in Power Query | The work is orchestration: move, then clean, then load, on a schedule | The transformation is code-first, custom, or at a scale Power Query struggles with |
| **Who does it** | Analysts, including people who know Excel and Power BI but not Python | Whoever owns the schedule — the pipeline calls the other tools | Data engineers who think in PySpark or Spark SQL |
| **Strength** | 300+ visual transformations, 100+ connectors, reusable across reports | Chaining, branching on success or failure, parameters, audit trail | Full code, libraries, custom logic, Spark-scale processing |
| **Weakness** | Not a warehouse; no row-level security; needs Fabric capacity | Does not transform well itself — it calls the tool that does | Needs code skills; a notebook nobody on the team enjoys opening is a notebook nobody maintains |

Three rules of thumb follow from that table. **Pick the dataflow** when the job is cleaning and reshaping, the sources are many and messy, and the people doing it know Power Query — the survey export with three spellings of the same region is a dataflow job. **Pick the pipeline** when the job is the sequence — the file arrives, then the cleaning runs, then the load, then the notification — and the cleaning itself is one step among several. **Pick the notebook** when the transformation needs code: a custom matching algorithm, a statistical model, a volume or complexity that makes a visual step list unwieldy. And when a transformation is needed in more than one place — the same cleaned respondent table feeding two reports and a warehouse — put it in a dataflow once, instead of copying the Power Query logic into every model and watching the copies drift apart.

## Try it yourself: clean one messy extract in an afternoon

In the trial workspace from Part 2, with the small programme extract from Part 3 and the pipeline from Part 5:

1. **Create the dataflow.** **+ New item**, **Dataflow Gen2**. Connect to the programme extract with **Get data** — the same CSV the pipeline copied in Part 5.
2. **Fix three real messes, as steps.** Standardise the region names (replace values, or merge with a small reference table), fix the date format (change type, and watch the preview catch the rows that fail), and remove duplicates on the natural key. Read the Applied Steps list after each fix — it should tell the story of the cleaning to a stranger.
3. **Add a destination.** On the Query settings panel, add a **Data destination** of Fabric Lakehouse Tables, pointing at the lakehouse from Part 3. Publish, and check the table appears — then query it from the lakehouse SQL endpoint and confirm the region names are now consistent.
4. **Refresh it, then change the source.** Change one value in the source CSV and refresh the dataflow manually. Confirm the lakehouse table follows. That is the moment the cleaning stops being a one-off edit and becomes a repeatable process.
5. **Put it inside the pipeline.** Add a Dataflow Gen2 activity to the Part 5 pipeline, chained after the copy and before the load's validation step. Run the pipeline end to end and read the run history: copy, clean, validate, load — four steps, one record, one schedule.

## Five tips before you build

1. **Name the queries for the next person.** "SurveyExport_Cleaned" beats "Query1". The Queries pane is the first thing the next analyst reads, and a good name is the cheapest documentation there is.
2. **Keep one dataflow per subject, not per report.** A dataflow that feeds three reports is an asset. A dataflow per report is the old copy-paste problem with a nicer editor. If two reports need the same cleaned table, they should share the dataflow.
3. **Check the preview after every risky step.** The Data Preview pane shows a subset of the data — use it after a type change, a merge or a pivot, when a silent failure is most likely. A step that looks right and is wrong is worse than a step that fails loudly.
4. **Decide Append or Replace before you publish.** For a warehouse destination, Append accumulates and Replace refreshes. Choosing wrong is quiet: Append on a reference table duplicates it a little more every run, and Replace on a transaction log erases history. Say which one, and why, in the query's name or description.
5. **Do not let the dataflow become the warehouse.** A dataflow prepares data; it does not govern it, version it or secure it row by row. When the cleaned tables need governance, modelling and access control, that is the warehouse and the semantic model from Parts 4 and 8 — let each layer do its own job.

A dataflow does not make the data better by itself. It makes the *cleaning* of the data visible, repeatable and reusable — a recipe instead of a habit, a step list instead of a memory. That is what turns a monthly spreadsheet chore into a process a small team can hand over without a phone call.

In Part 7, the work moves one step deeper still: **notebooks and Spark** — PySpark transformations on lakehouse data, for the cleaning that needs code.
