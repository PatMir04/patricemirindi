---
title: "Pipelines in Microsoft Fabric: copying and orchestrating data movement"
slug: "fabric-pipelines"
lang: "en"
date: "2026-12-30"
summary: "A Fabric pipeline is a logical grouping of activities that together perform one data task — copy, clean, load, notify — managed, deployed and scheduled as a single unit. This article covers the three activity types, the Copy job shortcut, schedules and triggers, and the one discipline that makes a scheduled load safe to re-run: idempotency."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "Data Factory", "Pipelines", "Data Movement", "Orchestration"]
sources: [{"title": "Pipeline overview - Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview"}, {"title": "Ingest data into your warehouse using pipelines - Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-pipelines"}]
published: true
review_ok: []
---

Part 4 chose the stores: a lakehouse, a warehouse, or both, with the data living once in OneLake. But a store does not fill itself. Somebody has to move the data in — the survey export from the field team, the monthly programme extract, the new partner file — and then do it again next month, and the month after that. Done by hand, that job fails the first time someone is on leave, or busy, or simply forgets which file was already loaded. A pipeline is Fabric's answer to that failure mode: the movement becomes a defined, repeatable job that runs on a schedule instead of on somebody's memory.

## What a pipeline is

A pipeline in Microsoft Fabric Data Factory is a logical grouping of activities that together perform a task — for example, a set of activities that ingest and clean log data, and then kick off a dataflow to analyse it ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview)). The key word is *grouping*: you manage, deploy and schedule the pipeline as a set, instead of managing each activity independently. You do not schedule a copy, then remember to schedule the cleaning, then remember to schedule the load. You schedule the pipeline, and the pipeline runs its activities in the order you defined.

Microsoft Learn's own example is a retailer that must process daily sales data from multiple stores: collect from point-of-sale systems, online orders and inventory databases; validate and clean it; transform it by calculating daily totals and applying business rules; load it into the warehouse; and notify the business intelligence team when the data is ready. A pipeline automates that entire workflow — it runs on schedule, handles errors, and shows each step. Swap "daily sales" for "monthly programme data" and the shape is exactly the one a programme team needs: collect the survey export and the partner extract, validate and clean them, calculate the indicators, load the gold tables, and tell the reporting team the numbers are ready.

## Three kinds of activity

Activities are the building blocks of a pipeline, and there are three main types ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview)):

- **Data movement activities** copy data between sources and destinations. The workhorse is the Copy data activity: take a file, a table or an extract from one place and land it in another — a CSV into the lakehouse, a table into the warehouse.
- **Data transformation activities** clean, aggregate and reshape the data. In Fabric these include Dataflow Gen2, notebooks, Spark job definitions, stored procedures and SQL scripts. A pipeline does not usually do the heavy transformation itself; it calls the tool that does, in the right order.
- **Control flow activities** add logic: conditions, loops, variables and error handling. They are what turn a list of steps into a workflow — *if the validation fails, stop and alert someone instead of loading bad data; if this is the first load of the month, run the full copy, otherwise run the incremental one.*

You chain activities together, and when one activity completes it can trigger the next based on success, failure or completion status. That chaining is where most of the value lives. A pipeline that copies data and then loads it regardless of whether the copy worked is barely better than doing it by hand. A pipeline that loads only on success, and sends an alert on failure, is a process you can trust while you are doing something else.

## The Copy job: the shortcut for a simple move

For a straightforward source-to-destination move, Fabric offers a guided shortcut: the Copy job. You create one from the workspace home screen — **+ New item**, then **Copy job** under Get data — pick the source from the OneLake catalog, preview the dataset, pick the destination, and choose the copy mode: **Full copy**, which loads all source data on every run, or **Incremental**, which loads only rows that changed since the previous run ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-warehouse/ingest-data-pipelines)). Review the summary, select **Save + Run**, and the pipeline canvas shows a Copy job activity with its source and destination already configured.

The Copy job is the right first step for a team that has never built a pipeline: one move, working, in minutes, with no code. But it is a starting point, not the whole story. The moment the move needs a cleaning step before it, a check after it, or a different behaviour when something fails, you move from the Copy job wizard to the full pipeline canvas and add activities around the copy. Learn the Copy job first, then outgrow it deliberately.

## How a run works: schedule, trigger, parameters

A pipeline run happens when a pipeline executes, and every run gets its own unique run ID that you can use for tracking and monitoring ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview)). There are three ways to start one:

- **On-demand:** select **Run** in the pipeline editor to trigger an immediate run. Save any changes first — the run uses the saved version.
- **Scheduled:** set up automatic runs based on time and frequency, specifying start and end dates, frequency and time zone. This is the monthly-load case: the survey export lands on the 5th, the pipeline runs on the 6th at 7 a.m., every month, without anyone remembering.
- **Event-based:** use event triggers to start the pipeline when something happens, such as new files arriving in a data lake or changes in a database. The pipeline waits for the data instead of running on a clock and finding nothing there.

Two more components make pipelines reusable instead of one-off. **Parameters** let you pass different values when you run the pipeline, so the same pipeline can process different datasets or use different configurations — one pipeline, run once per country with the country as a parameter, instead of three near-identical pipelines. **Variables** store temporary values during execution, which you use to pass data between activities or make decisions based on runtime conditions — the row count from the copy step, for example, deciding whether the load step runs at all.

## Monitoring: knowing what happened

Fabric provides monitoring for pipelines: real-time progress as a run executes, with a visual indicator for each activity's status; run history to review past executions and spot patterns; performance metrics on execution times and resource usage; and an audit trail recording who ran which pipeline when, with start times, end times, activity durations, error messages and data lineage ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/pipeline-overview)). For a programme team, the run history is the quiet hero: when a donor asks why the March numbers changed, the answer is not a memory but a record — which pipeline ran, when, how long each step took, and whether anything failed and was retried.

That record is also what makes a pipeline auditable in a way a manual load never is. A person copying files by hand leaves no trail. A pipeline leaves one by construction.

## The discipline that makes re-runs safe: idempotency

Scheduling a pipeline creates a new risk that a manual process does not have: the pipeline will run again. It will run on schedule, it will be retried after a failure, and someone will re-run it by hand to "make sure". If running the same load twice creates duplicates or double counts, every one of those re-runs corrupts the data. A pipeline is only safe to schedule if it is **idempotent** — producing the same result no matter how many times the same load runs.

Four patterns do most of the work, and they are the same ones Patrice uses in the pipelines he designs for clients:

1. **Load by partition, not by append.** Key every run to a business date or a batch, and overwrite that partition — `INSERT OVERWRITE`, or Delta Lake `replaceWhere` on the partition column — instead of appending to it. Re-running simply rewrites the same slice.
2. **Upsert on the business key.** Where rows arrive individually, use `MERGE`: match on the natural key, update when changed, insert when new. The same source row can land any number of times and still exist once.
3. **Deduplicate explicitly before writing.** `ROW_NUMBER()` over the business key, ordered by the latest update timestamp, keeping row 1 — because sources do resend records, and the pipeline should assume it.
4. **Publish atomically.** Land and clean in a staging area, run row-count and key checks, and only then swap or merge into the table readers use. A failed run leaves the last good version untouched, never a half-loaded table.

Two supporting habits complete the picture: keep a checkpoint or watermark of what has already been processed, so incremental runs resume instead of restarting from the beginning; and let late-arriving data land in its own business-date partition rather than today's, so history stays correct when a field team submits March data in April. A pipeline built this way can be retried, backfilled and re-run by anyone on the team without a phone call first — which is the whole point of automating it.

## Try it yourself: automate one load in an afternoon

In the trial workspace from Part 2, with the small programme extract from Part 3:

1. **Start with a Copy job.** Move the extract into the lakehouse with the guided wizard — full copy first. Run it on demand and watch the run appear in the monitoring view, with its own run ID.
2. **Add a second activity, chained on success.** After the copy, add a notebook or a stored procedure that validates the load — a row count, a check that every region code is known. Chain it so it runs only if the copy succeeded, and add a control-flow branch that stops the pipeline and surfaces an error if the check fails.
3. **Make it idempotent before you schedule it.** Change the load to overwrite the business-date partition instead of appending. Then run the pipeline twice in a row, on purpose, and confirm the table is identical after the second run. That test — run it twice, nothing changes — is the test that earns the right to schedule it.
4. **Schedule it, with a parameter.** Give the pipeline a parameter for the business date, schedule it to run daily or weekly, and pass a different date on the next manual run to prove the same pipeline handles a different slice.
5. **Read the run history.** After two or three runs, open the monitoring view and answer three questions from the record alone: when did each run start and end, how long did each activity take, and did anything fail? If you can answer from the history, the pipeline is documented. If you cannot, add the logging before the pipeline matters.

## Five tips before you automate

1. **Start simple, then add complexity.** One copy, working and monitored, beats a five-activity workflow that nobody has seen run end to end. Add the validation, then the branching, then the parameters — one at a time, each verified.
2. **Parameterise connections and file paths.** A pipeline with the source file name hard-coded in it is a pipeline that has to be edited for every new file. Parameters are what make one pipeline serve many loads.
3. **Plan for failure, not just success.** Retry logic and an alternative path on failure are part of the design, not an afterthought. Decide in advance what happens when the source file is missing: does the pipeline wait, fail loudly, or load yesterday's data and say so?
4. **Test with sample data before production.** Validate the pipeline on a small, known extract — where you already know the right row count and the right indicator values — before pointing it at the real monthly load.
5. **Review execution times regularly.** A copy that took two minutes in January and twenty in June is telling you something about the source, the volume or the design. The monitoring view is not just for failures; it is where slow decay shows up first.

A pipeline does not make the data better. It makes the movement of the data reliable, visible and repeatable — and it makes the question "did the load run?" answerable from a record instead of from memory. That is what turns a monthly scramble into a process a small team can actually sustain.

In Part 6, the work moves one step deeper: **Dataflows Gen2** — Power Query transformations in a low-code canvas, and when to pick a dataflow over a pipeline activity for the cleaning itself.
