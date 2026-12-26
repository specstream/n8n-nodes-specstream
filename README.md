# n8n-nodes-specstream

An [n8n](https://n8n.io) community node for [SpecStream](https://specstream.ai), the live web data engine for teams and agents. It puts the Search API, the Extract API, research reports and Deep Search in a workflow. For Deep Search, describe a list in plain words, review the price, approve a maximum, and pass every match, each with its sources, to the next node.

Nothing in Deep Search runs without a price you approved. A trigger or a schedule alone never spends money. Web Search and Extract Pages take a flat price from your balance on each call, with no quote and no approval.

## Install

In n8n, go to **Settings > Community nodes**, choose **Install** and enter `n8n-nodes-specstream`.

Create an API key under **Agents & API** in your SpecStream workspace, then add a **SpecStream API** credential in n8n with that key.

## Operations

### Search API

**Web Search** answers a question from the live web in a few seconds (`GET /v1/web-search`). Write the Search Query in everyday words, 1 to 2,000 characters. Turn on Include Passages to also get the main text of the top matching pages. The Search API is the most accurate web search API in the world ([scores and method](https://specstream.ai/benchmarks)).

### Extract API

**Extract Pages** returns the main text, title and published date of up to 20 URLs a call, read live, or from SpecStream's own dated copy when a page is slow or refuses (`POST /v1/extract`). It reads web pages, PDF, Word and Excel. Separate the URLs with newlines or commas, and choose Markdown or Plain Text as the Output Format.

### Research API

**Research** answers a question with a written report from the live web, and links each cited sentence to the page it was read from, with its read time (`POST /v1/research`). Write the Question in plain words, up to 15,000 characters.

| Field | What it does |
| --- | --- |
| Question | The question to answer, in plain words |
| Depth | Quick ($0.10 a report, about a minute), Standard ($0.30, about four minutes) or Deep ($1.00, about five minutes). The price is taken from your balance once, when the report is delivered |
| Wait for the Report | On by default: the step waits until the report is ready (up to Most Minutes to Wait under Options, 10 by default, 30 at most) and returns it. Off: the step returns the Report ID at once, and you read the report later with Get Research Report |
| Options | Length (Short, Standard or Long), Most Minutes to Wait, Only These Sites, Not These Sites, and a Run Key so a retry gets the same report and is not charged twice |

Each Research run is one paid report, so keep Depth on Quick while you build a workflow. The output item holds `status`, `price_usd` and the report: `report.content` is the text with `[1]` markers, `report.citations` gives each cited sentence its page and read time, and `report.sources` lists every page read.

**Get Research Report** reads a report by its **Report ID** (the `id` that Research returns, for example `rr_...`): its status, its text and the page behind each cited sentence (`GET /v1/research/{id}`). Reading a report is free. Use it after Research with Wait for the Report turned off, or to read a report again later.

### Deep Search

Deep Search returns structured rows. Its operations in the **SpecStream** node follow the same order as the product: ask, read, price, approve, read the results.

| Operation | What it does |
| --- | --- |
| Find a List | Describes a list in plain words, prices it and starts it when the price is within your Maximum Price. Returns the List ID |
| Find Rows | The rows of a list that hold a value in a column (any column when Column is empty), each with the page it was read from. Accepts the List ID or the list's link |
| Get List Results | One item per matching row, each with the page it was read from. Turn on Return All to follow every page of a long list, or set a Limit |
| Read Request | Reads a request in your own words and returns how SpecStream understood it, with a request hash |
| Review Quote | Prices that request, or more results, added details or a recheck on an earlier run (set Earlier Run ID for those). Returns the quote, its hash and the maximum |
| Approve Quoted Work | Approves that exact quote. You type the maximum in dollars (`Confirm Max USD`); there is no default, and zero is refused |

Optional settings (Run Key, Locale, Project ID) sit under **Options** on the operation they belong to.

The **SpecStream Trigger** node starts a workflow when a run completes, a monitor finds new or changed records, or records are added to a collection. It checks the signature of every event.

Use a stable `Stable Execution Key` on Approve Quoted Work. If a retry happens, the same key returns the same work and you do not pay twice.

## Examples

**Search the web in one step.** Add the SpecStream node, choose **Web Search** and set Search Query to:

```
Which US states passed a data broker registration law in 2026?
```

Run it. The node returns one item with the answer's sources, each with its URL and the time it was read, and `price_usd`, what the call cost ($0.005).

**Research, then read the report later.** Two SpecStream nodes in a row:

1. **Research** with Question `What changed in EU AI Act obligations for general purpose AI models in 2026?`, Depth **Quick** and Wait for the Report **off**. It returns at once with the Report ID in `id` and the price in `price_usd` ($0.10).
2. **Get Research Report** with Report ID set to the expression `{{ $json.id }}`. When `status` is `completed`, `report.content` holds the report and `report.citations` the page behind each cited sentence. Put a Wait node of about a minute between the two steps for a Quick report, or turn Wait for the Report on in step 1 and skip step 2.

## Workflows

Three importable workflows are in the [`workflows/` folder on GitHub](https://github.com/specstream/n8n-nodes-specstream/tree/main/workflows):

- `compile-confirm-run.json`: read, price, approve and fetch results
- `export-hubspot-sheets-slack.json`: send finished results to HubSpot, Google Sheets and Slack
- `export-salesforce-pipedrive.json`: send finished results to Salesforce and Pipedrive

## Pricing

New accounts start with $2 of credit, no card. The Search API costs $5 per 1,000 searches of up to 10 results, or $1 on the fast tier. The Extract API costs $0.80 per 1,000 pages, and a page with no text is free. A research report costs $0.10 (Quick), $0.30 (Standard) or $1.00 (Deep), taken once when the report is delivered, and reading it with Get Research Report is free. In Deep Search, a delivered result costs 5 cents, 15 cents or $1 depending on how many facts it carries. No result, no charge. See [pricing](https://specstream.ai/pricing).

## Develop

```sh
npm install
npm run build
npm run lint
npm test
```

The package is published from GitHub Actions with provenance, as n8n requires. Source and issues: [github.com/specstream/n8n-nodes-specstream](https://github.com/specstream/n8n-nodes-specstream). MIT license.

## Related data and plans

* Side by side: [SerpApi alternative](https://specstream.ai/alternatives/serpapi), [Exa alternative](https://specstream.ai/alternatives/exa), [Tavily alternative](https://specstream.ai/alternatives/tavily), [Firecrawl alternative](https://specstream.ai/alternatives/firecrawl)
* Open samples with DOIs: [SpecStream tools](https://zenodo.org/records/23904369) and [Open Web Authority 100K](https://zenodo.org/records/24798026)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)

## Live Web Data Store and Market Reports

SpecStream publishes 58.9M+ ready CSV datasets ($29, $49, $99, and $249 USD, free 5 row sample CSV on every page, no account required):

* [SpecStream Data Store](https://specstream.ai/data)
* [Verified Market Reports](https://specstream.ai/reports)
* [Companies Using Vercel](https://specstream.ai/data/companies-using/vercel)
* [Companies Using Lovable](https://specstream.ai/data/companies-using/lovable)
* [Companies Using OpenAI as a Subprocessor](https://specstream.ai/data/subprocessors/vendor/openai)
* [US Gyms and Fitness Centers](https://specstream.ai/data/businesses/gyms/united-states)
