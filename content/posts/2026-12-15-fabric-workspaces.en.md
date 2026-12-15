---
title: "Workspaces in Microsoft Fabric: where everything lives"
slug: "fabric-workspaces"
lang: "en"
date: "2026-12-15"
summary: "A Fabric workspace is the container every item lives in — and the first security boundary in the whole platform. One workspace per project, four roles, one capacity: get that shape right and the lakehouse, the pipeline and the report all inherit it. Get it wrong and you spend the project untangling who can see what."
series: "fabric"
seriesLabel: "Microsoft Fabric & Power BI"
tags: ["Microsoft Fabric", "Workspaces", "OneLake", "Power BI"]
sources: [{"title": "Roles in workspaces in Microsoft Fabric", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/fundamentals/roles-workspaces"}, {"title": "Create a workspace", "publisher": "Microsoft Learn", "url": "https://learn.microsoft.com/en-us/fabric/data-engineering/tutorial-lakehouse-get-started"}]
published: true
review_ok: []
---

Part 1 drew the map of Microsoft Fabric: seven workloads, one lake, one pool of capacity. This article is about the first thing you actually touch on that map — the workspace. It is the container everything lives in, and it is also the first security boundary in the platform. Every lakehouse, pipeline, notebook, semantic model and report sits inside a workspace, and the decisions you make about workspaces shape who can see what, what the work costs to run, and whether a project survives its first handover.

## What a workspace is

A workspace is a container for Fabric items that sits on top of OneLake and divides the lake into separate containers that can be secured independently ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/fundamentals/roles-workspaces)). Think of it the way Part 1 described OneLake as OneDrive for files: if OneLake is the whole drive, a workspace is a shared folder with its own lock. Two workspaces can hold the same kind of items and never see each other.

That is the whole point. A workspace is not a folder for tidiness; it is the unit of collaboration, security and billing. The people you add to it, the capacity it runs on, and the items inside it travel together. So the first design question is never "what do I put in a workspace?" — it is "who is this project for, and what should they be allowed to do?"

The answer, for a small programme team, is almost always one workspace per project. A workspace per programme, or per project within a programme, keeps the indicator definitions, the pipeline and the report for one piece of work in one place, with one set of people. The alternative — one big workspace for everything, or one workspace per person — is how teams end up with a lakehouse nobody can find and a report nobody dares to touch.

There is one exception worth knowing: every user also has a personal workspace, "My Workspace", which is theirs alone. That is where solo experiments belong. The moment a second person needs the work, it belongs in a shared workspace.

## Who can do what: four roles

Access to a workspace is controlled by four roles, and a role applies to every item inside the workspace. There is no per-item exception at this level — if someone is a Viewer, they can view everything in the workspace; if they are a Contributor, they can change everything in it. That is why the role decision matters more than any setting inside an item.

- **Admin** — full control. Only an Admin can update or delete the workspace, add or remove people (including other Admins), connect the workspace to a Git repository, or create a workspace identity. Keep this to one or two people who own the workspace.
- **Member** — builds content and manages the team. A Member can create, edit and delete items, run pipelines and notebooks, share content, and add people as Member, Contributor or Viewer. A Member cannot add Admins and cannot remove anyone — changing or removing access is an Admin's job.
- **Contributor** — does the hands-on work. A Contributor can create, edit and delete items and run pipelines and notebooks, but cannot manage access at all. This is the right role for the data engineer or report developer doing the building.
- **Viewer** — reads, does not change. A Viewer can open content, view pipeline and notebook outputs, and read data. One detail surprises many teams: a Viewer can still connect to the SQL analytics endpoint of a lakehouse or warehouse and read the data with T-SQL. Viewer means read-only, not blind.

Assign roles to people or to groups — a security group or a Microsoft 365 group — rather than to individuals one by one. A group survives a colleague leaving; a list of names does not. And apply the same rule as with the indicator definitions in Part 1: decide who counts before you build. Add people when the workspace is created, not after the first sharing mistake.

## Capacity: what the workspace runs on

A workspace does not run on its own. It is assigned to a capacity — the shared pool of compute that the workloads draw on — and that assignment is part of creating it. When you create a workspace, under Advanced you choose its type: a Fabric trial capacity, a paid Fabric capacity, or a Power BI Premium capacity ([Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-engineering/tutorial-lakehouse-get-started)). Start on the free trial while you are learning: sign up for the free Fabric trial first, then create the workspace on the trial capacity.

Two consequences follow from that choice. First, the capacity is shared across the workspaces assigned to it, so a heavy pipeline in one workspace can slow a report in another — the reason Part 1 said to watch what each run consumes. Second, a workspace can be moved to a different capacity later, so the trial is not a trap: learn on the trial, move the workspace to paid capacity when the work becomes production. The workspace, its items and its people move together.

## Organising a project so it survives the first handover

Workspaces are also where a project becomes maintainable. Three habits, all cheap at the start and expensive later:

1. **One workspace per project, plain names.** `seymour-index-reporting`, not `test-final-v2`. Names are the first documentation a new colleague reads, and the workspace list is the first page they open.
2. **Separate development from production.** The grown-up version of this is deployment pipelines: a workspace assigned to a development stage, another to test, another to production, with content promoted between them. You do not need that on day one — but do not build your only copy of a report in the same workspace where you experiment. A workspace for learning and a workspace for the real thing is the smallest version of the same idea.
3. **Connect the workspace to Git early.** Only an Admin can do it, and it needs a Fabric capacity, but once connected the workspace's items are versioned like any other code. That is what makes the handover survivable: the next person can see what changed, when, and why, instead of inheriting a workspace whose history lives in someone's memory.

Fabric also lets administrators group workspaces into domains — for example, one domain per programme area — which is how a larger organisation keeps dozens of workspaces findable. For a small team, knowing domains exist is enough; the workspace itself is the unit that matters day to day.

## Try it yourself: set up a workspace properly

Fifteen minutes, in the trial, with the lakehouse from Part 1 in mind:

1. **Start the free trial** from your profile picture in the Fabric portal, if you have not already.
2. **Create a workspace.** Workspaces, then + New workspace. Give it a plain project name and a one-line description of what it is for. Under Advanced, choose the Fabric Trial capacity.
3. **Add one colleague as Viewer and one as Contributor.** Use groups if you have them. Notice what each of them can and cannot do — the Contributor can create an item, the Viewer cannot.
4. **Create a second workspace for experiments**, named so nobody mistakes it for the real one. This is the habit that keeps the project workspace tidy.
5. **Open the workspace settings and look at what only an Admin can change.** Capacity assignment, Git connection, access management. If you are the Admin, that list is your job description for this workspace.

## Five tips before you organise anything serious

1. **Decide the roles before you add the people.** Admin for the one or two owners, Member sparingly for team leads, Contributor for builders, Viewer for everyone who needs to read. If you cannot say why someone is a Member rather than a Contributor, they are a Contributor.
2. **Never give Admin to be polite.** Admin can delete the workspace and remove other Admins. It is a job, not a thank-you.
3. **Remember the Viewer can still query.** A Viewer reading data through the SQL endpoint is by design, not a leak — but it means "Viewer" is not the same as "cannot see the data". If the data itself must be restricted, that is a job for the governance in Part 10, not for the workspace role.
4. **Keep test items out of the project workspace.** The experiment workspace exists for exactly that. A project workspace with three half-finished lakehouses is a project nobody trusts.
5. **Write the workspace's purpose down, in the workspace.** A one-line description — what project, whose indicators, who owns it — is the cheapest handover document you will ever write.

A workspace is the least glamorous piece of Fabric, and that is exactly why it comes second in this series. The lakehouse, the pipeline and the semantic model all inherit the shape you set here: who can touch them, what they cost to run, and whether anyone can find them in six months. Get the container right, and the contents stay manageable.

In Part 3, the next piece of the map: **lakehouses** — Delta tables, files, and the SQL endpoint that turns a folder of files into something you can query.
