<p align="center">
  <a href="https://colrows.com">
    <img src="https://raw.githubusercontent.com/colrows/.github/HEAD/profile/assets/colrows-banner.jpg" alt="Colrows: the semantic execution layer for enterprise AI" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://colrows.com">Website</a> ·
  <a href="https://colrows.com/docs/saas/">Docs</a> ·
  <a href="https://www.youtube.com/watch?v=7Z6E3lCETLs">Watch the demo</a> ·
  <a href="https://cal.com/yogendra-colrows/30min"><b>Book a demo</b></a> ·
  <a href="https://www.linkedin.com/company/colrows">LinkedIn</a>
</p>

# Colrows: the semantic execution layer for enterprise AI

Two AI agents can read the same warehouse and give you two different revenue numbers. Each agent guesses what "revenue" means and which tables to join.

Colrows removes the guess. It builds a typed, versioned semantic graph from your databases, data catalogs, BI tools and documents. It resolves each question through that graph, checks the SQL before it runs, and runs it on your own warehouse. People, dashboards and AI agents use the same definitions and the same access rules.

Our product code is private. This page explains how the product works, and links to the public docs for each part.

## How a question becomes an answer

<p align="center">
  <img src="https://raw.githubusercontent.com/colrows/.github/HEAD/profile/assets/colrows-architecture.jpg" alt="Colrows sits between the people and AI agents that ask questions and your data, which stays in place" width="100%">
</p>

1. **Intent.** A person, an application or an AI agent asks a question.
2. **Context resolution.** Colrows finds the metrics, terms, tables and stored values that the question needs. Vector search suggests candidates. Each candidate must then pass a check against the current graph and the access of the caller.
3. **Constrained planning.** Joins come only from governed relationships, and each one records its columns and cardinality. If two paths are possible, or no path exists, Colrows reports it and does not pick one silently.
4. **Governed execution.** AI can draft the SQL, but Colrows does not trust the draft. It checks that the SQL is read-only, that the caller has access, and that the cost is within limits. Then it runs the SQL in the dialect of your engine and records an audit trail.

Read the [core concepts](https://colrows.com/docs/saas/concepts.html), the [7-step pipeline](https://colrows.com/how-it-works/) or the [architecture whitepaper](https://colrows.com/whitepapers/semantic-execution-layer-for-enterprise-ai/), which gives the algorithms.

## Inside the semantic graph

| Asset | What it holds |
| :-- | :-- |
| **Metric** | Meaning, valid grain, dependencies, usage guidance |
| **Business term** | Definition and synonyms, with a variant for each persona if necessary |
| **Table relationship** | Join columns, operators and cardinality |
| **Category set** | Coded values with labels, so `status = 'A'` means Active |
| **Entity, event, action** | The things in your business, and what happens to them |
| **Verified query** | SQL that a curator approved for a known question |

A change never overwrites a definition. It makes a new version, and each earlier version stays readable. You can see which definitions produced a number, months after the query ran.

See the [semantic layer docs](https://colrows.com/docs/saas/semantic-layer.html).

## How the graph stays correct

A semantic layer is easy to build once and hard to keep true. Colrows traces each change to the definitions that depend on it.

| When this changes | Colrows does this |
| :-- | :-- |
| A column is dropped | It withdraws each metric, query and join that depends on the column until they are repaired |
| A document redefines a term | It opens a conflict for a curator and overwrites nothing |
| Two definitions of a metric disagree | It runs both on your warehouse and shows if the numbers match |
| Three users make the same correction | It asks a curator, whose answer updates the graph |

Colrows can add a definition on its own when the evidence is strong. It does not hide this. Each definition behind an answer is marked `CONFIRMED` if a person approved that version, or `INFERRED` if no person has.

You can also test a metric against a figure that your business published, such as the revenue in a board deck. The default tolerance is 0.5%.

Read [how the semantic layer maintains itself](https://colrows.com/docs/saas/how-context-stays-current.html).

## Access rules that run before the query

On a datasource with restricted access, nothing is readable until a rule allows it. This rule gives each user the orders from their own region, and does not include two personal columns:

```json
{
  "ruleType": "TABLE",
  "effect": "ALLOW",
  "resourceSelector": {
    "tableName": "orders",
    "excludedColumns": ["email", "phone"]
  },
  "rowFilter": {
    "operator": "EQ",
    "left":  { "kind": "COLUMN",  "name": "region" },
    "right": { "kind": "SUBJECT", "name": "region" }
  }
}
```

The same rules apply to a person in the workspace and to an AI agent. If a user attribute is missing or expired, the rule does not let the request through.

See [data access control](https://colrows.com/docs/saas/data-access-control.html) for roles, attributes, row filters and masking.

## Agents with limits that a prompt cannot change

Your agent code, model calls and model keys stay on your own infrastructure. Colrows controls what each agent can do with your data:

- **Reviewed spec.** A person approves the scope, the tools and the limits of each agent version before it runs.
- **Short-lived token.** Each run gets its own token. The token never permits raw SQL.
- **Check on each call.** Colrows compares each tool call with the spec, for any model or framework.
- **Check on the answer.** Each finding must cite evidence from the same run. If the evidence is not real, the run fails.

Read about the [agent control plane](https://colrows.com/docs/saas/quorum.html), or [build your first agent](https://colrows.com/docs/saas/build-your-first-agent.html).

## Answers from documents

[Document Intelligence](https://colrows.com/document-intelligence/) quotes the source passage for each claim and obeys the permissions of each document. If the evidence is not there, it says so. For questions such as "how many contracts have this clause?", it reads every document in the collection, up to 1,000, and gives a result for each one.

## How Colrows is different

Most semantic layers store metric definitions that a team writes and BI tools read. Colrows is a semantic execution layer: it also builds the definitions, keeps them current, and controls the query that runs.

| | Typical semantic layer | Colrows |
| :-- | :-- | :-- |
| **Made for** | BI tools and dashboards | AI agents, apps and people |
| **Model** | A team writes and maintains it | Built from evidence, with people for conflicts |
| **Joins** | A modeler declares them | Found from keys, data profiles and query history |
| **Output** | Metric values through an API or BI tool | Governed SQL for 16+ engines |
| **Files** | Usually a separate tool | Answers that quote the source |

Compare Colrows with [Cube](https://colrows.com/colrows-vs-cube/), [dbt Semantic Layer](https://colrows.com/colrows-vs-dbt-semantic-layer/), [Looker](https://colrows.com/colrows-vs-looker/), [AtScale](https://colrows.com/colrows-vs-atscale/), [ThoughtSpot](https://colrows.com/colrows-vs-thoughtspot/) or [Databricks Genie](https://colrows.com/colrows-vs-databricks-genie/).

## Connect and build

**Try it with sample data.** [Create an account](https://cloud.colrows.com/register) and ask a question. The shared workspace includes a sample PostgreSQL database, so you do not need a warehouse. The [quickstart](https://colrows.com/docs/saas/quickstart.html) takes less than ten minutes.

**Connect ChatGPT, Claude, Cursor or Codex.** Add this URL as a custom [MCP connector](https://colrows.com/docs/saas/mcp.html), then approve access in your browser. Queries run with your own permissions.

```text
https://cloud.colrows.com/api/mcp/mcp-clients
```

**Connect your own agent or application.** Use the agent MCP endpoint or the [HTTP API](https://colrows.com/docs/saas/http-api.html).

**Connect your data.** Colrows works with Snowflake, Databricks, BigQuery, Redshift, PostgreSQL, MySQL, ClickHouse, Trino, Oracle, SQL Server and [more](https://colrows.com/docs/saas/datasource.html). Your data stays in place.

## Research

We publish our research because this category is new, and buyers need evidence to judge it.

- [Semantic layer accuracy benchmark](https://colrows.com/research/). The same queries scored 14.5% with raw LLM text-to-SQL and 98.2% through the Colrows compiler. We ran this test ourselves, so also test Colrows on your own data.
- [Text-to-SQL benchmarks in 2026](https://colrows.com/blogs/text-to-sql-benchmark/). Spider 2.0, BIRD and BEAVER scores, and the errors in the benchmarks.
- [From data gravity to semantic gravity](https://colrows.com/whitepapers/the-rise-of-semantic-gravity/). Why we think semantic platforms will become the control plane for enterprise AI.
- [Definitions are the foundation, causality is the payload](https://colrows.com/whitepapers/definitions-foundation-causality-payload/). How to explain why a metric changed, with reasons that add up.
- [Company brain for enterprise AI](https://colrows.com/blogs/company-brain-for-enterprise-ai/). How a governed semantic graph answers the "Company Brain" idea in Y Combinator's Summer 2026 Requests for Startups.

New to the subject? Read [What is a semantic layer?](https://colrows.com/what-is-a-semantic-layer/) or the [glossary](https://colrows.com/glossary/). New articles go on the [blog](https://colrows.com/blog.html).

## Talk to us

Bring one question that your dashboards answer in two different ways. In a 30-minute demo, we show you the compiled SQL, the join path and the audit trail.

**[Book a demo](https://cal.com/yogendra-colrows/30min)** or write to [dev@colrows.com](mailto:dev@colrows.com). An engineer reads every message.

[Pricing](https://colrows.com/pricing.html) · [Deployment service](https://colrows.com/services/) · [AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-rravsgrh2jsik) · [Release notes](https://colrows.com/release-notes.html) · [About](https://colrows.com/about/) · [Contact](https://colrows.com/contact.html)

<sub>Colrows is a product of Alterbasics Technologies Pvt Ltd. Offices in Pune, India; Dubai, UAE; and Marlborough, USA.</sub>
