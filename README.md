<p align="center">
  <img src="docs/brand/hero.jpg" alt="Redstring Research" width="100%">
</p>

# Redstring Research

Redstring Research sends one research brief to several AI researchers at once, checks every claim they return against its source, and writes a single PDF report from what survives.

It is open source and self-hosted. You deploy your own copy, add your own API keys, and start research from Slack, from an agent such as Grok Bot, or from the built-in dashboard.

The name comes from the detective's evidence board, where a red string ties each clue to the place it came from.

> **Status.** The design is finished and the build has started. Nothing in this repository runs yet. [PLAN.md](PLAN.md) lists the build phases and what each one has to prove.

## Why it exists

A deep research tool gives you one model's reading of the web. The report looks finished, and you have no way to tell which sentences the model made up.

Redstring Research runs six researchers on the same brief and then treats their six drafts the way a careful analyst would.

- It merges what they agree on and records which researchers said it.
- It keeps contradictions and settles them against the live source.
- It opens every cited page and checks that the claim is there.
- It removes invented quotes and corrects reworded ones to match the source.
- It goes back once for anything still thin.

The report is then written only from claims that went through that process.

## How a run works

<p align="center">
  <img src="docs/brand/how-it-works.jpg" alt="Six researchers, organized claims, verified claims, one report" width="100%">
</p>

```mermaid
flowchart LR
  B[Research brief] --> R[Researching]
  R --> O[Organizing]
  O --> V[Verifying]
  V --> F[Following up]
  F --> W[Writing]
  W --> D[PDF report]
```

| Stage | What happens |
|---|---|
| Researching | Every enabled researcher gets the identical brief and works alone. None of them sees another's output. |
| Organizing | Each researcher's report is broken into claims. Duplicates merge. Contradictions are kept as conflicts. |
| Verifying | Every source is fetched and read. Each fact and quote gets a verification status. Conflicts are resolved here. |
| Following up | A coverage audit grades each section. Gaps become narrow follow-up questions for the fast researchers. This happens once. |
| Writing | The report is written from claims only and rendered to PDF. |

A slow or broken researcher does not block a run. Each has a deadline, and the run continues once enough of them have finished.

## The researchers

| Researcher | Kind | Key you need | On by default |
|---|---|---|---|
| Perplexity Sonar Deep Research | Native | OpenRouter | Yes |
| OpenAI Deep Research | Native | OpenRouter | Yes |
| Gemini Deep Research | Native | Google | Yes |
| Exa Agent | Native | Exa | Yes |
| Claude research loop | Loop | OpenRouter | Yes |
| Grok research loop, with X search | Loop | OpenRouter | Yes |
| Parallel Task | Native | Parallel | When you add a key |
| Tavily Research | Native | Tavily | When you add a key |

A native researcher is a vendor's own deep research product. A loop researcher is a research process this project runs itself, using a vendor's model and search tool.

A researcher takes part in runs when its key is present. An OpenRouter key alone enables four of them, which is enough to start.

Search tools work the same way. Exa Search and Firecrawl are used whenever their keys are present.

## What "verified" means

Every fact and quote in a report carries one of four statuses.

| Status | Meaning | Where it appears |
|---|---|---|
| Verified | The source says this, as written. | Report body |
| Corrected | The source says something slightly different. The claim was rewritten to match it. | Report body |
| Unconfirmed | The source could not be reached, or does not mention this. | Marked inline. Unconfirmed quotes are listed as leads and never shown as quotes. |
| Refuted | The source contradicts this, or does not exist. | Audit appendix only |

Each source also gets a tier, judged against the kind of claim it backs. A vendor's pricing page is a primary source for a price. A forum post is a primary source for what its author said, and a weak one for a market size.

A researcher's own reasoning is labeled as a judgment and attributed. It is never given a verification status.

## The report

Every report is one PDF with the same page order.

1. Cover sheet
2. Verification key, a one-page guide to the statuses with the numbers for this run
3. Executive summary
4. Body sections for the research type
5. Leads
6. Conflicts and how each one resolved
7. Sources, grouped by tier
8. Audit appendix, listing refuted claims by researcher

## Research types

| Type | Use it for |
|---|---|
| Product idea | Testing an idea before you build it. Covers competitors, pricing, real user complaints with quotes, gaps, and where to differentiate. |
| Competitor analysis | A close look at the competitors of a product that already exists. |
| Product or service evaluation | Choosing between products or vendors. |
| General topic | Anything else. |

Each type has a brief template with required fields. Whatever you use to start research asks for any field you left out, so every researcher answers the same fully specified question.

Product idea and competitor analysis reports end with a handoff block, a fixed ten-field summary built for positioning work.

## Where you start research

- **Slack.** Mention the app, answer its questions in the thread, and get the PDF back in the same thread.
- **An agent.** Grok Bot or any agent that speaks MCP can fetch a brief template, start a run, and collect the report. A plain HTTP API does the same.
- **The dashboard.** Fill in the brief as a form.

The dashboard also holds your keys, your settings, and the full history of every run with its errors, costs, claims, and report. A failed run can resume from the stage that broke without paying again for finished work.

## Depth

| Depth | What changes |
|---|---|
| Quick | No follow-up round. |
| Standard | The default. Includes the follow-up round. |
| Max | Follow-up round, plus the most thorough version of each native researcher. |

Every run has a spend cap. When a run reaches it, the follow-up round is skipped and the report says so.

## Deploy your own

Deployment will be one click on Railway. The template creates the service, a Postgres database, and a storage bucket.

1. Click Deploy.
2. Open the URL Railway gives you and create the owner login.
3. Paste your keys into the Keys page.

The Deploy button will be added here with the first release.

Two things to know before you deploy.

**You pay vendors directly.** Redstring Research adds no fee. Each run costs whatever your enabled researchers and search tools charge, and the run page shows the total.

**Your brief goes to every enabled researcher.** If a brief contains something a vendor should not see, switch that researcher off in Settings first.

## How it is measured

The repository includes a fixed set of golden briefs. Each one runs through the full pipeline and through a single researcher alone, and both produce a scorecard.

- Verified claims and verified quotes
- Distinct primary sources
- Sections graded complete
- Refuted claims caught, by researcher
- Cost and duration

The target at Standard depth is at least twice the verified quotes and twice the distinct primary sources of the single-researcher baseline, with no refuted claim in the report body.

## Project documents

| File | What it is |
|---|---|
| [PLAN.md](PLAN.md) | The build plan, phase by phase |
| [CONTEXT.md](CONTEXT.md) | The glossary. Code, UI, and docs use these terms. |
| [docs/adr](docs/adr) | Decisions that would be hard to reverse, with the options that lost |
| [AGENTS.md](AGENTS.md) | Rules for anyone building here, human or AI |
| [templates/briefs](templates/briefs) | The brief templates |

## Contributing

The easiest contribution is a new researcher or search tool. Each one is a single adapter file, a registry entry, and a connection test. [AGENTS.md](AGENTS.md) has the rules.

## License

MIT
