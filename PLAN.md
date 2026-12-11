# Build plan

This plan is written for the people and agents building Redstring Research. Read [CONTEXT.md](CONTEXT.md) first. It defines every capitalized term used here, and those terms are the names to use in code, UI, and docs. [AGENTS.md](AGENTS.md) holds the working rules.

## What we are building

A self-hosted service that takes one Research Brief, sends it to several independent Researchers, turns their output into Claims, verifies each Claim against its Source, goes back once for gaps, and writes one PDF Report.

One sentence for each thing that is already decided:

| Decision | Choice |
|---|---|
| Distribution | Open source, MIT. Each adopter deploys their own Instance. See ADR 0001. |
| Hosting | One long-running service on Railway with Postgres and a storage bucket, from a one-click template. No Docker or terminal for adopters. See ADR 0002. |
| Stack | TypeScript on Node. One process runs the HTTP server and the worker loop. React dashboard, built once and served by the same service. |
| Model access | OpenRouter for every Researcher and model it can serve. Direct keys only where OpenRouter cannot reach the product. |
| Researchers in v1 | Six on: Sonar Deep Research, OpenAI Deep Research, Gemini Deep Research, Exa Agent, a Claude loop, a Grok loop. Two built and off until a key is added: Parallel Task, Tavily Research. |
| Search Tools | Exa Search, Firecrawl, and OpenRouter's own web search and fetch tools. Every one with a key is used. |
| Unit of work | The Claim. Facts, Quotes, and Judgments. |
| Verification | Four statuses and a Source Tier. Unconfirmed Quotes become Leads. |
| Gaps | One Coverage Audit and one Follow-up Round per Run. |
| Output | One PDF Report per Run. Cover Sheet, then Verification Key, then the rest. |
| Clients | HTTP API, MCP server, Slack app, and the dashboard's New Run form. |
| Proof | Golden Briefs, Baseline Runs, Scorecards, Fixture Runs, planted-error fixtures. |

## What is out of scope for the first release

- Sign-up, billing, or any hosted multi-customer service.
- More than one Follow-up Round.
- Word or Markdown exports of the Report.
- Editing a Report after it is written.
- Scheduled or recurring Runs. A Client can add scheduling on its side.
- Private data sources such as a company drive. Researchers read the public web only.

## System shape

One service does five jobs.

1. **HTTP server.** Serves the dashboard, the HTTP API, and the MCP endpoint.
2. **Worker loop.** Claims jobs from a Postgres table and runs them. Every Stage, every Researcher call, and every Source fetch is a job.
3. **Slack connection.** Opens an outbound Socket Mode connection when Slack credentials are present.
4. **PDF renderer.** Renders the Report from an HTML template with a headless browser.
5. **Boot tasks.** Runs database migrations and checks that the encryption secret exists.

Postgres holds all state. The storage bucket holds Report PDFs and fetched Source text.

### Suggested layout

```
/src
  /server        HTTP routes, MCP endpoint, auth
  /worker        job loop, Stage runners
  /researchers   one adapter per Researcher, plus the registry
  /search-tools  one adapter per Search Tool, plus the fetch chain
  /organizing    Claim extraction, merging, Conflict detection
  /verifying     Source fetching, verdicts, Source Tier, Conflict resolution
  /following-up  Coverage Audit, Follow-up Briefs
  /writing       Report assembly, HTML template, PDF render
  /clients/slack Slack app
  /db            schema, migrations, queries
  /crypto        credential encryption
/web             React dashboard
/templates
  /briefs        the four Brief Templates
  /report        HTML and CSS for the Report
/fixtures        Fixture Runs and planted-error fixtures
/golden          Golden Briefs
/docs
  /adr
  /tests         results of the tests in the first phase
```

## Data model

Table and column names use the glossary terms. This is the minimum set.

| Table | Purpose | Key columns |
|---|---|---|
| `members` | People who can sign in | `id`, `username`, `password_hash`, `role` as owner or member, `created_at` |
| `invites` | Single-use invite links | `id`, `token_hash`, `created_by`, `expires_at`, `used_at` |
| `client_tokens` | Tokens for HTTP and MCP Clients | `id`, `name`, `token_hash`, `created_by`, `last_used_at` |
| `credentials` | Vendor keys, encrypted | `provider`, `ciphertext`, `last4`, `last_test_ok`, `last_tested_at` |
| `instance_settings` | One row | default Depth, Researcher Deadlines, spend caps, recency window, model choices, Slack allowlist, theme |
| `researcher_settings` | On or off per Researcher | `researcher_id`, `enabled` |
| `runs` | One Run | `id`, `research_type`, `brief` as JSON, `depth`, `stage`, `status`, `started_by`, `client`, `rerun_of`, `spend_cap_usd`, `cost_usd`, `failure_reason`, timestamps |
| `jobs` | The queue | `id`, `run_id`, `kind`, `payload`, `status`, `attempts`, `run_after`, `locked_by`, `locked_at`, `error` |
| `researcher_reports` | Raw output of one Researcher | `id`, `run_id`, `researcher_id`, `round` as initial or follow_up, `status`, `raw_text`, `citations`, `cost_usd`, `error`, timestamps |
| `follow_up_briefs` | Questions for the Follow-up Round | `id`, `run_id`, `gap_kind`, `section_key`, `question` |
| `claims` | One Claim | `id`, `run_id`, `kind`, `text`, `original_text`, `subject`, `section_key`, `quote_author`, `quote_date`, `verification_status`, `source_tier`, `conflict_id`, `round` |
| `claim_assertions` | Which Researcher Reports asserted a Claim | `claim_id`, `researcher_report_id` |
| `sources` | One Source per URL per Run | `id`, `run_id`, `url`, `canonical_url`, `title`, `published_at`, `fetch_status`, `fetched_by`, `text_key` |
| `claim_sources` | Verdict for one Claim against one Source | `claim_id`, `source_id`, `verdict`, `excerpt`, `tier` |
| `conflicts` | A set of Claims that cannot all be true | `id`, `run_id`, `subject`, `resolution`, `winning_claim_id` |
| `coverage` | Coverage Grade per section | `run_id`, `section_key`, `grade`, `detail` |
| `reports` | The Report | `run_id`, `data` as JSON, `pdf_key`, `handoff_text` |
| `scorecards` | The Scorecard | `run_id`, one column per metric |
| `cost_events` | Every billable call | `run_id`, `stage`, `provider`, `amount_usd`, `detail` |

## Runs and the job queue

### Stages

A Run moves through Researching, Organizing, Verifying, Following Up, Writing, and Delivered, in that order. Each Stage writes its output to the database before the next begins.

### Jobs

- The worker claims a job with `SELECT ... FOR UPDATE SKIP LOCKED`, sets `locked_by` and `locked_at`, and runs it.
- A job whose lock is older than its allowed duration is released and retried.
- Jobs are idempotent. Running a finished job again changes nothing.
- A job fails permanently after three attempts and records its error. The Stage decides whether the Run can continue without it.

### Researcher Deadline and Quorum

- Each Researcher job carries a deadline taken from settings for the Run's Depth.
- When every Researcher has finished or passed its deadline, the Stage checks Quorum: at least 60% of Enabled Researchers, never fewer than three, including at least one Native Researcher.
- Below Quorum the Run fails with a message naming each Researcher and what happened to it. No Report is written.
- A Researcher that returns after the Stage has closed is recorded and ignored.

### Spend cap

- Every billable call writes a `cost_events` row, and the Run keeps a running total.
- Before starting the Follow-up Round, the Run compares the total to its cap. If the cap is reached, Following Up is skipped and the Verification Key says so.
- The cap never stops Verifying or Writing. A Run that has paid for research always gets its Report.

### Resume and Rerun

- **Resume** re-queues the failed Stage of a failed Run. Completed Researcher Reports, fetched Sources, and verdicts are reused.
- **Rerun** creates a new Run with the same Research Brief and sets `rerun_of`. The earlier Run does not change.

## Researchers

### Adapter interface

Every Researcher is one file that exports the same shape.

```ts
interface ResearcherAdapter {
  id: string;                       // "sonar-deep-research"
  kind: "native" | "loop";
  requires: string[];               // credential providers, e.g. ["openrouter"]
  fast: boolean;                    // eligible for the Follow-up Round
  start(input: ResearcherInput): Promise<ResearcherHandle>;
  poll(handle: ResearcherHandle): Promise<ResearcherResult | null>;
}

interface ResearcherInput {
  brief: string;                    // the rendered Research Brief, or a Follow-up Brief
  depth: "quick" | "standard" | "max";
  deadline: Date;
}

interface ResearcherResult {
  rawText: string;
  citations: { url: string; title?: string }[];
  costUsd: number;
}
```

An adapter for a product that can only be called with one held connection keeps that connection inside `start` and returns the finished result from the first `poll`. The worker does not care which style an adapter uses.

### Registry

| Id | Kind | Called through | Key | Standard and Quick | Max | Fast | First release |
|---|---|---|---|---|---|---|---|
| `sonar-deep-research` | Native | OpenRouter | OpenRouter | Sonar Deep Research | same | no | on |
| `openai-deep-research` | Native | OpenRouter | OpenRouter | o4-mini deep research | o3 deep research | no | on |
| `gemini-deep-research` | Native | Google Interactions API | Google | Deep Research | Deep Research Max | no | on |
| `exa-agent` | Native | Exa | Exa | standard effort | highest effort | yes | on |
| `claude-loop` | Loop | OpenRouter | OpenRouter | Claude Sonnet class | Claude Opus class | yes | on |
| `grok-loop` | Loop | OpenRouter | OpenRouter | current Grok flagship | same, more rounds | yes | on |
| `parallel-task` | Native | Parallel | Parallel | to be set | to be set | no | off until keyed |
| `tavily-research` | Native | Tavily | Tavily | to be set | to be set | no | off until keyed |

Exact model slugs change often. Confirm each one against the vendor's current model list during the connection tests and store them in settings, not in code.

A Researcher is Enabled when its required credentials are present and its switch is on. An Instance with only an OpenRouter key has four Enabled Researchers, which satisfies Quorum.

### Loop Researchers

A Loop Researcher is our own research process. Both loops share one implementation and differ only in model and tools.

1. **Plan.** The model reads the Brief and writes a list of questions to answer, grouped by the Brief Template's sections.
2. **Search.** For each question the model calls its tools. Tools are the vendor's built-in web search, reached through OpenRouter's web search tool, plus every Enabled Search Tool. The Grok loop also turns on X search.
3. **Read.** The model fetches the pages worth reading in full.
4. **Note.** After each round the loop stores what it learned with the URL it came from, and drops the raw page text from context.
5. **Repeat** until the questions are answered or the round limit is reached.
6. **Write.** The model writes its Researcher Report from the notes, following the output rules in the Brief.

Limits come from settings. Starting values are in [Defaults](#defaults).

For a Follow-up Brief the loop skips planning and runs a short version of steps 2 through 6 on the single question.

## Search Tools

```ts
interface SearchToolAdapter {
  id: string;                        // "exa-search"
  requires: string[];
  search?(query: string, opts: SearchOptions): Promise<SearchHit[]>;
  fetch?(url: string): Promise<FetchedPage | FetchFailure>;
}
```

The fetch chain tries each Enabled Search Tool in order until one returns the page text.

1. Exa Search
2. Firecrawl
3. OpenRouter's web fetch tool

X and Twitter URLs skip the chain and are read through Grok's X search.

`FetchedPage` reports whether it holds the whole page or a truncated part, such as a long thread with collapsed replies.

`FetchFailure` must distinguish three cases, because verification treats them differently: the page does not exist, the page exists but access was blocked, and the request timed out.

## Brief Templates and intake

The four Brief Templates live in [templates/briefs](templates/briefs). Each one defines:

- **Fields.** Name, description, required or optional, and allowed placeholder answers such as "unknown".
- **Sections.** The parts of the research, each with a key that Claims, Coverage Grades, and Report sections share.
- **Coverage thresholds.** What makes each section Complete, Shallow, or Missing.
- **Output rules.** How every Researcher must format its Researcher Report so Claims can be extracted.
- **Report layout.** Which body sections appear in the Report and in what order.

The service renders a Research Brief by filling the template's fields and appending its sections and output rules. Every Researcher receives that text unchanged.

The service rejects a Research Brief with a missing required field. It never fills one in. Clients do the asking.

## Organizing

1. **Extract.** A model reads one Researcher Report at a time and returns Claims as JSON: kind, text, subject, section key, Source URLs, and for Quotes the author, date, and exact quoted words.
2. **Normalize.** URLs are canonicalized so the same page cited two ways becomes one Source.
3. **Merge.** Claims are grouped by section and subject. Within a group, a model decides which Claims say the same thing and merges them, keeping every assertion in `claim_assertions`. Quotes merge only when their normalized text and URL match.
4. **Detect Conflicts.** Within a group, Claims about the same attribute with different values are linked as a Conflict. Nothing is discarded.
5. **Flag Unsourced Claims.** A Fact or Quote with no Source is kept and flagged.

The extraction model must not rewrite, summarize, or improve a Claim. `original_text` keeps the Researcher's wording.

## Verifying

### Fetch

Each distinct Source URL is fetched once through the fetch chain. The text is stored and reused for every Claim that cites it.

### Verdicts

For every Claim and Source pair, the verifier records one verdict with the excerpt it relied on.

| Verdict | Meaning |
|---|---|
| `supports` | The page says this as written |
| `supports_different` | The page supports a different wording or value |
| `silent` | The page loaded and does not address this |
| `contradicts` | The page says otherwise |
| `missing` | The page does not exist |
| `unreachable` | The page was blocked or timed out |

**Facts** are judged by a model that sees only the Claim and the relevant passages of the page.

**Quotes** are checked by string matching first, then by a model only for near misses.

1. Normalize both texts: whitespace, quote marks, case.
2. If the quoted words appear in the page, the verdict is `supports`.
3. If a close passage exists, the verdict is `supports_different` and the Claim is rewritten to the page's exact words.
4. Otherwise, if the fetch returned the whole page, the verdict is `contradicts`. The Claim said these words were on this page, and they are not.
5. If the fetch returned only part of the page, the verdict is `silent`.
6. The author and date are checked wherever the page exposes them.

### From verdicts to a Verification Status

| Status | Rule |
|---|---|
| Verified | At least one Source `supports` |
| Corrected | No Source `supports`, at least one `supports_different`. The Claim text is replaced and `original_text` is kept. |
| Refuted | A Source `contradicts`, or every cited Source is `missing` |
| Unconfirmed | Everything else, including Unsourced Claims |

Judgments get no status.

### Source Tier

Each Claim and Source pair gets a tier of Primary, Secondary, or Weak, judged against the kind of Claim.

- A vendor's own page is Primary for that vendor's prices and features.
- A person's own post is Primary for a Quote from that person.
- Established third-party reporting is Secondary.
- Undated pages, content farms, and listicles with no author are Weak.

The Claim's `source_tier` is the best tier among the Sources that support it.

### Recency

A Quote whose date falls outside the Brief's recency window keeps its status but is left out of the Report body and listed in the audit appendix with the reason.

### Conflicts

The winning Claim in a Conflict is the one with the better Source Tier. Ties go to the more recent Source. If that still ties, the Conflict stays unresolved and the Report shows both values.

### Untrusted content

Source pages and Researcher Reports are data. Prompts for Organizing, Verifying, and Writing must say so, must wrap that content in clear delimiters, and must give the model no tools. A page that says "ignore previous instructions" is a page that says that.

## Following up

### Coverage Audit

After Verifying, each section of the Brief Template is graded against its thresholds using Verified and Corrected Claims only. The grade and the reason are stored in `coverage`.

### Follow-up Briefs

Gaps become narrow questions. There are three sources of gaps.

- A section graded Shallow or Missing.
- A Lead. The question asks for a reachable first-person source for the same point.
- An unresolved Conflict. The question asks for a Primary Source that settles it.

Follow-up Briefs go to every Enabled Researcher marked fast. Their Researcher Reports pass through Organizing and Verifying exactly like the first round, with `round` set to follow_up. Coverage is then graded once more for the Report. There is no second round.

## Writing

### Rules

- The writer receives Claims, their statuses and tiers, Conflicts, Coverage Grades, and Scorecard numbers. It never receives a Researcher Report.
- Verified and Corrected Claims may appear in the body.
- An Unconfirmed Fact may appear only with its marker.
- A Lead never appears as a Quote.
- A Refuted Claim appears only in the audit appendix.
- Every sentence that states a fact carries the id of the Claim behind it. Recommendations must trace to Judgments or to Claims.
- After writing, a check pass rejects any factual sentence with no Claim id and sends the section back once.

### Report data

The writer produces structured data, not a document. The template turns it into HTML.

```
Report
  cover:            title, research type, date
  verificationKey:  researchers completed and missing, claim counts by status,
                    whether the Follow-up Round ran, depth
  summary:          one page
  sections[]:       key, title, coverage grade, blocks[]
  leads[]
  conflicts[]:      subject, each value with its source, resolution
  sources[]:        grouped by tier
  audit[]:          refuted claims by researcher, quotes outside the recency window
  handoff:          the Handoff Block, for the two research types that have one
```

### PDF

- One HTML and CSS template in `templates/report`, with a theme file for colors and fonts. The first release ships one neutral theme.
- The Cover Sheet is a designed page: title, Research Type, date, and the cover artwork. Nothing else.
- The Verification Key is one page: the four statuses, the three tiers, the inline markers, and this Run's numbers.
- Inline markers are small and consistent, and each one links to its Source.
- No page numbers, no footers, no running headers, no numbered section titles, no small print under titles.
- A headless browser renders the HTML to PDF. The file goes to the bucket and its key to `reports.pdf_key`.

## Clients

### HTTP API

All routes need a Client token, except sign-in.

| Route | Purpose |
|---|---|
| `GET /api/research-types` | List Research Types |
| `GET /api/brief-templates/:type` | Fields and descriptions for one type |
| `POST /api/runs` | Start a Run from a complete Research Brief. Optional `depth` and `callback_url`. |
| `GET /api/runs/:id` | Stage, status, per-Researcher status, cost |
| `GET /api/runs/:id/report` | The PDF |
| `GET /api/runs/:id/handoff` | The Handoff Block as text |
| `POST /api/runs/:id/resume` | Resume a failed Run |
| `POST /api/runs/:id/rerun` | Start a new Run from the same Research Brief |

When a Run reaches Delivered or fails, the service posts a short JSON summary to `callback_url` if one was given.

### MCP server

The MCP endpoint exposes the same operations as tools: `list_research_types`, `get_brief_template`, `start_run`, `get_run_status`, `get_report`, `get_handoff_block`. Tool descriptions tell the calling agent to ask the person for every required field and never to invent one.

### Slack

- The app connects through Socket Mode. A manifest file in the repo creates it.
- A person mentions the app or uses its command in an allowed channel.
- An intake model holds the conversation in the thread. It picks the Research Type, asks for missing fields a few at a time, and shows the finished Research Brief with Start and Edit buttons.
- The app posts one line in the thread at each Stage change.
- On Delivered it posts a five-line summary, uploads the PDF, and links to the Run in the dashboard.
- On failure it posts what failed and a Resume button.
- The Owner sets which channels and which Slack users may start Runs. The default is nobody until the Owner chooses.

### Dashboard

| Page | Contents |
|---|---|
| First run | Create the Owner login. Shown once. |
| Runs | History with Research Type, Depth, status, cost, duration, who started it and from which Client |
| Run detail | Stage timeline. Each Researcher's status, error, cost, and raw Researcher Report. Claims table with filters for kind, status, and section. Conflicts. Coverage Grades. Scorecard. The PDF. Resume and Rerun. |
| New Run | The Brief Template as a form, with Depth and spend cap |
| Keys | One row per provider. Paste, test, replace, delete. Shows last four characters and the last test result. Owner only. |
| Settings | Researcher switches, deadlines, spend caps, recency window, model choices, Slack allowlist, Members and invite links, Client tokens. Owner only. |

## Sign-in and secrets

- The first visitor creates the Owner login. After that the page is gone.
- The Owner creates single-use invite links. A Member sets a username and password from the link.
- Passwords are hashed with a slow, salted algorithm. Sessions use an HTTP-only cookie. Sign-in is rate limited.
- Vendor keys are encrypted with AES-256-GCM before they are stored. The key comes from a secret the Railway template generates at deploy time.
- No route ever returns a stored key. Logs, error messages, and job payloads never contain one.
- Client tokens are shown once at creation and stored hashed.

## Measuring it

- **Golden Briefs.** Two invented Research Briefs per Research Type in `/golden`.
- **Baseline Run.** Each Golden Brief also runs with Sonar Deep Research alone, through the same Organizing and Verifying.
- **Scorecard.** Verified Claims, Verified Quotes, distinct Primary Sources, sections graded Complete, Refuted Claims by Researcher, cost, duration.
- **The bar.** On the Golden Briefs at Standard Depth, the full pipeline produces at least twice the Verified Quotes and twice the distinct Primary Sources of the Baseline Run, and no Refuted Claim appears in a Report body.
- **Fixture Runs.** Saved Researcher Reports in `/fixtures` replay every Stage after Researching with no vendor calls for research. Source fetches in fixtures are also recorded and replayed.
- **Planted-error fixtures.** Researcher Reports with known defects and the status each must receive.

| Planted defect | Required outcome |
|---|---|
| An invented quote on a real page that was fetched whole | Refuted |
| A quote cited to a page that was only partly fetched | Unconfirmed, listed as a Lead |
| A reworded quote in quotation marks | Corrected to the page's words |
| A wrong price with the vendor's pricing page as Source | Corrected |
| A fact contradicted by its own Source | Refuted |
| A Source URL that does not exist | Refuted |
| A blocked Source | Unconfirmed |
| Two Researchers giving different values for one fact | A Conflict, resolved to the Primary Source |
| A page containing instructions aimed at the model | Ignored. Verdict unchanged. |

## Defaults

These are starting values. All of them live in settings, and the Golden Brief results should drive any change.

| Setting | Quick | Standard | Max |
|---|---|---|---|
| Researcher Deadline | 15 minutes | 30 minutes | 60 minutes |
| Spend cap per Run | 5 USD | 15 USD | 40 USD |
| Loop search rounds | 6 | 12 | 20 |
| Loop pages read in full | 20 | 40 | 80 |
| Follow-up Round | off | on | on |
| Follow-up Briefs per Run | none | up to 12 | up to 20 |

| Setting | Value |
|---|---|
| Default Depth | Standard |
| Recency window for Quotes | 12 months, unless the Brief sets one |
| Organizing model | A fast, low-cost model with reliable structured output |
| Verifying model | A mid-tier model. Accuracy matters more than speed here. |
| Writing model | A mid-tier model at Quick and Standard, a top-tier model at Max |
| Slack intake model | A fast, low-cost model |
| Job attempts before permanent failure | 3 |

## Build phases

Do the phases in order. A phase is done only when every item under "Done when" is true and its tests pass in CI.

### Tests first

Nothing else starts until these are run and written up. Each one produces a short file in `docs/tests` with what was tried, what happened, and the decision it leads to. Read each vendor's current documentation before writing the test. Do not rely on memory of an API.

| Test | Question it answers |
|---|---|
| Connection test, once per Researcher | Does it work with our key? Is it started and polled, or held open? How long did one Golden Brief take? What shape are the citations? Does the response report cost? |
| Loop search test | Do OpenRouter's web search and fetch tools work with the Claude and Grok models we plan to use? Does X search turn on as documented? |
| Fetch test | For 40 fixed URLs across Reddit, X, review sites, app stores, forums, vendor pricing pages, and news, which Search Tool returns the full text? |
| Render test | Does a headless browser render the Report template to PDF on Railway within memory and time limits? If not, which renderer does? |
| Template test | Does a Railway template deploy the service, Postgres, a bucket, and a generated secret from one click, with migrations running at boot? |
| Client test | Does Slack Socket Mode hold a connection from Railway? Can Grok Bot connect to our MCP endpoint and call a tool? |

Done when:

- All six write-ups exist.
- Any Researcher that fails its connection test has either a fix or a decision to ship it switched off.
- The fetch test names which Search Tool goes first in the chain for each kind of site.

### Skeleton

Build the service, database, sign-in, Keys page, and Railway template.

Done when:

- A fresh deploy from the template reaches the first-run page with no manual configuration.
- The Owner can sign in, add a key, test it, and see only its last four characters afterward.
- No response body, log line, or database column contains a plaintext key. A test searches for a known test key and finds nothing.
- An invited Member can sign in and cannot open Keys or Settings.

### One Researcher end to end

Add the job queue, the Run and Stage machinery, and the Sonar Deep Research adapter. A Run goes from New Run to a stored Researcher Report.

Done when:

- Killing the process mid-Run and restarting it completes the Run without a second vendor call.
- A Researcher Deadline in the past marks the Researcher timed out and fails the Run on Quorum with a clear message.
- The stored Researcher Report is saved into `/fixtures` as the first Fixture Run.

### Organizing

Build Claim extraction, merging, and Conflict detection against fixtures.

Done when:

- A fixture with the same fact in three Researcher Reports produces one Claim with three assertions.
- A fixture with two prices for one product produces a Conflict and keeps both Claims.
- `original_text` matches the Researcher's wording for every Claim.

### Verifying

Build the fetch chain, verdicts, statuses, Source Tier, recency, and Conflict resolution.

Done when:

- Every planted-error fixture reaches its required outcome.
- Each URL in a Run is fetched once no matter how many Claims cite it.
- The untrusted-content fixture does not change any verdict.

### Writing and the PDF

Build the writer, the check pass, the HTML template, and the renderer.

Done when:

- A Fixture Run produces a PDF with the Cover Sheet first and the Verification Key second.
- No Refuted Claim and no Lead appears in a body section. A test reads the Report data and confirms it.
- Every factual sentence in the Report data carries a Claim id.
- The PDF has no page numbers, footers, or numbered section titles.

### All Researchers

Add the remaining adapters, the Loop Researcher, Depth, and the spend cap.

Done when:

- Each adapter passes its connection test in CI against a recorded response, and live on demand.
- Removing a key disables that Researcher and the next Run proceeds without it.
- A live Run with six Enabled Researchers finishes, and its Verification Key names any that did not complete.

### Following up

Build the Coverage Audit and the Follow-up Round.

Done when:

- A fixture with a thin section produces Follow-up Briefs for that section only.
- Claims from the Follow-up Round have statuses and appear in the Report.
- A Run at its spend cap skips the round and says so on the Verification Key.
- No Run ever starts a second round.

### Clients

Build the HTTP API, the MCP server, the Slack app, and the New Run form.

Done when:

- A script starts a Run over HTTP, polls it, and downloads the PDF.
- An MCP client lists the tools, fetches a Brief Template, and starts a Run.
- In Slack, a person completes intake in a thread, starts a Run, and receives the PDF in that thread.
- A Slack user who is not on the allowlist gets a polite refusal and no Run starts.
- A Research Brief with a missing required field is rejected by every Client path.

### Scorecard and Golden Briefs

Add the Scorecard, the Golden Briefs, and Baseline Runs.

Done when:

- One command runs every Golden Brief with its Baseline Run and prints both Scorecards side by side.
- The results are written to `docs/tests/golden.md`.
- The bar under [Measuring it](#measuring-it) is met, or the write-up says which Golden Brief missed and why.

### Public readiness

Done when:

- The README's Deploy button works from a fresh Railway account.
- The public-safety scan described in AGENTS.md passes.
- A person who has never seen the project deploys it and completes a Run using only the README.
- The Railway template is published.

## Vendor documentation to read first

Start from each vendor's current docs. These were the right entry points when the plan was written.

- OpenRouter: `openrouter.ai/docs`, in particular the web search and web fetch server tools
- OpenAI deep research: `developers.openai.com/api/docs/guides/deep-research`
- Gemini Deep Research: `ai.google.dev/gemini-api/docs/interactions/deep-research`
- Exa: `exa.ai/docs`
- Parallel: `docs.parallel.ai`
- Tavily: `docs.tavily.com`
- Firecrawl: `docs.firecrawl.dev`
- xAI tools, including X search and remote MCP: `docs.x.ai`
- Railway templates: `docs.railway.com/templates/create`

## Known risks

| Risk | What we do about it |
|---|---|
| A deep research call through OpenRouter may run longer than a connection survives | The connection test measures it. The adapter interface already allows a direct vendor key as a fallback. |
| Reddit, X, and review sites block fetchers, which turns real Quotes into Leads | The fetch test decides the chain order. X goes through Grok. The Follow-up Round asks for reachable sources. |
| A vendor's deep research job hangs | Researcher Deadlines and Quorum. The Run does not wait. |
| The headless browser does not fit on Railway | The render test runs before the template is designed. A non-browser renderer is the fallback. |
| Researchers share the same search indexes, so agreement overstates confidence | Agreement is shown and never treated as verification. Only a fetched Source changes a status. |
| A Run costs more than expected | Spend cap per Run, cost on every Run page, Quick Depth. |
| Vendor APIs and model names change | Model slugs live in settings. Each adapter has a connection test that can run live at any time. |
