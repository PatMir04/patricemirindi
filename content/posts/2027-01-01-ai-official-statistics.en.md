---
title: "Ask the source, not the model: how AI is learning to quote official statistics"
slug: "ai-official-statistics"
lang: "en"
date: "2027-01-01"
summary: "Chatbots are good with words and unreliable with numbers. In 2026, statistical agencies and the World Bank moved to fix that by letting AI fetch figures from official APIs instead of recalling them. Here is what changed, and five habits any team can copy."
series: "trends"
tags: ["AI", "Official statistics", "Data", "World Bank"]
related_projects: []
sources: [{"title": "StatGPT: AI for Official Statistics (Departmental Paper No. 26/04, March 2026)", "publisher": "International Monetary Fund", "url": "https://www.imf.org/en/publications/departmental-papers-policy-papers/issues/2026/03/10/statgpt-ai-for-official-statistics-573514"}, {"title": "Data360 MCP Server", "publisher": "World Bank", "url": "https://github.com/worldbank/data360-mcp"}, {"title": "From Open Data to AI-Ready Data: Building the Foundations for Responsible AI in Development (July 2025)", "publisher": "World Bank Data Blog", "url": "https://blogs.worldbank.org/en/opendata/from-open-data-to-ai-ready-data--building-the-foundations-for-re"}, {"title": "What MeasureDev 2026 Means for Official Statistics (May 2026)", "publisher": "Open Data Watch", "url": "https://opendatawatch.com/blog/what-measuring-development-2026-means-for-official-statistics/"}, {"title": "Global Network AI Webinar Series: Key Messages (June 2026)", "publisher": "UN Statistics Division", "url": "https://unstats.un.org/capacity-development/global-network-of-data-officers-and-statisticians/ai-webinars/Global%20Network%20AI%20Webinar%20Series%20Key%20Messages.pdf"}, {"title": "State of the Statistical System 2026 (June 2026)", "publisher": "Office for Statistics Regulation (UK)", "url": "https://osr.statisticsauthority.gov.uk/publication/state-of-the-statistical-system-2026/pages/6/"}, {"title": "Federal Statistics Enters the Age of AI — Carefully (July 2026)", "publisher": "National Academies of Sciences, Engineering, and Medicine", "url": "https://www.nationalacademies.org/news/federal-statistics-enters-the-age-of-ai-carefully"}]
published: true
review_ok: []
---

Ask a general chatbot for a country's inflation rate or electricity access and you will usually get a confident, well-written answer. Whether the number is right is another matter. In 2026 the people who produce official statistics stopped treating this as a curiosity and started fixing it. The fix is simple to describe: let the AI understand the question, but make it fetch the number from the official source instead of recalling it.

This article looks at what changed this year, why it matters for any organisation that publishes or relies on numbers, and five habits you can adopt without waiting for anyone else.

## The problem: "reasonable" numbers that are wrong

In March 2026 the IMF's Statistics Department published *StatGPT: AI for Official Statistics*. Its diagnosis is blunt: off-the-shelf generative AI tools are strong at summarising text but poor at delivering official statistics, and they "frequently provide dangerously 'reasonable' but incorrect figures." A wrong number that looks plausible is worse than an obvious error, because nobody stops to check it.

The paper's answer is to separate two jobs. The language model interprets the question in plain language and turns it into a structured query against an official statistics API. The figure itself comes back from the agency's published data, exactly as published. The model never invents the number; it only finds the right door to knock on.

The UN Statistics Division reached the same conclusion through a different route. Its Global Network of Data Officers and Statisticians ran five webinars on AI in June 2026, and the key messages are clear: "trust and metadata are the foundations of AI-ready dissemination," generic models can hallucinate and lack provenance, and trustworthy AI answers need structured metadata, live data access and provenance tracking.

## The plumbing: APIs and "MCP servers"

The practical tool behind this shift has an awkward name: the Model Context Protocol, or MCP. It is an open standard that lets an AI assistant call outside tools and data sources in a predictable way. For statistics, an MCP server acts like a reference librarian that only answers from the official catalogue.

The World Bank published one for its Data360 platform. Its open-source [Data360 MCP server](https://github.com/worldbank/data360-mcp) lets AI agents search indicators, read their metadata and retrieve time series, with the stated aim of doing so "without hallucinating data values." The first versions appeared on the Python Package Index in December 2025 and February 2026. It grew out of the World Bank's 2025 work on "AI-ready data," which it defines as data that is "systematically organized and thoroughly documented" so that both people and machines understand what it means.

The idea is spreading. At the Measuring Development conference reported by Open Data Watch in May 2026, UNICEF's Chief Statistician noted that more than 30 MCP servers for official statistics had launched in the previous 18 months, about 30% of them from governments or agencies. Open Data Watch also sounded a useful warning: without coordination, AI tools risk repeating the fragmentation that open data spent a decade trying to undo.

## What careful adopters are learning

Enthusiasm is being matched by caution, and that is good news. The UK's Office for Statistics Regulation found in its *State of the Statistical System 2026* report (June 2026) that AI activity is increasing but that "AI use in official statistics remains limited," with capacity and priorities shaping how much innovation happens. Its recommendation is practical: explain how existing quality standards apply when AI is used, so producers apply them consistently and say openly how AI tools are used.

In the United States, the National Academies' July 2026 summary of an AI day for federal statistics made a similar point. Large language models have reduced manual coding of survey answers, but validation is still needed to see where errors concentrate and when a human must review. One speaker put it well: "Without statistical framing, we risk optimizing the wrong thing extremely well."

The common thread: AI earns trust in statistics when it is boring in the right places — traceable, tested and documented.

## Five habits any team can copy

You do not need to be a statistics office to use these ideas. Any programme, ministry unit or non-profit that reports numbers can apply them.

1. **Publish numbers through a stable source.** A spreadsheet emailed around cannot be queried reliably by anyone, human or AI. A table with stable indicator codes, behind an API or at least a fixed URL, can.
2. **Treat metadata as part of the product.** Definitions, units, coverage and the latest year are what let a reader — or a model — tell two similar indicators apart. The UN key messages put metadata at the foundation for a reason.
3. **Let AI route, not recall.** If you build an assistant, have it look up figures from your own data and show where each came from. The chatbot on this site works on the same principle in a small way: it answers questions about my work from the site's own content and links back to the pages it used.
4. **Keep a person on the final check.** Use AI to draft, classify and search, then have someone who knows the data review anything that will be published or used for a decision.
5. **Test with questions you already know the answer to.** Keep a short list of known figures and ask your tool for them every time you change it. If it gets one wrong, you have found a problem before your readers do.

## Why this matters now

For development and public-sector teams, the direction of travel is encouraging. The world's main data publishers are making their figures easier for AI tools to retrieve correctly, which means faster answers for staff who are not analysts, without giving up accuracy. The organisations that benefit most will be the ones whose own data is already clean, documented and published in a predictable place.

That is also how this site's [development indicators dashboard](/data-analytics.html) is built: every chart pulls directly from the World Bank Indicators API and shows its source and indicator code, rather than relying on copied numbers. If your team wants its reports, dashboards or internal assistants to quote the source rather than guess, I am glad to help you set up the data and the checks behind them. [Start a conversation](/contact.html).
