# Redstring Research

A headless service that sends one research request to several independent AI researchers, reconciles and verifies what they return, and produces a single report.

## Language

**Research Type**:
The kind of research being asked for. One of: Product Idea, Competitor Analysis, Product/Service Evaluation, General Topic.
_Avoid_: mode, use case, category

**Brief Template**:
The set of required fields and the research structure for one Research Type.
_Avoid_: intake form, prompt template

**Research Brief**:
A completed Brief Template for one piece of research. Every required field holds a value the person supplied or confirmed; nothing is invented on their behalf.
_Avoid_: prompt, query, request

**Researcher**:
One model's independent run against the Research Brief. Researchers never see each other's work.
_Avoid_: model, agent, provider

**Native Researcher**:
A Researcher where the vendor runs the whole research process and returns a finished report.
_Avoid_: deep research model

**Loop Researcher**:
A Researcher where the pipeline's own code runs the research process (plan, search, read, iterate, write) using a vendor's model and search tool.
_Avoid_: custom researcher, agent loop

**Researcher Report**:
The raw output one Researcher returns. Stored for audit; never used directly to write the final result.
_Avoid_: result, response, findings

**Claim**:
One atomic, checkable statement extracted from one or more Researcher Reports, tied to its Sources and to the Researchers that asserted it. Every Claim is a Fact, a Quote, or a Judgment.
_Avoid_: finding, data point, insight

**Fact**:
A Claim about the world that a Source can confirm or contradict, such as a price, a feature, or a date.

**Quote**:
A Claim that a named or handled real person said specific words, with author, date, and location.
_Avoid_: testimonial, voice of customer

**Judgment**:
A Claim that is a Researcher's own reasoning or recommendation. It can be attributed but not checked against a Source.
_Avoid_: inference, opinion, insight

**Source**:
The page, post, or document a Researcher cites as the origin of a Claim.
_Avoid_: citation, reference, link

**Unsourced Claim**:
A Fact or Quote for which no Researcher gave a Source.

**Conflict**:
Two or more Claims about the same subject that cannot all be true. Conflicts are preserved, never resolved by picking the more common answer.
_Avoid_: discrepancy, mismatch

**Verification Status**:
The outcome of checking a Fact or Quote against its Source. One of: Verified (the Source supports the Claim as written), Corrected (the Source supports a different wording or value, and the Claim was rewritten to match), Unconfirmed (the Source could not be reached or is silent), Refuted (the Source contradicts the Claim or does not exist). Judgments have no Verification Status.
_Avoid_: confidence, validated, fact-checked

**Source Tier**:
How fitting a Source is for the kind of Claim it backs. One of: Primary, Secondary, Weak. The same Source can be Primary for a Quote and Weak for a Fact.
_Avoid_: reliability score, trust score, domain authority

**Lead**:
An Unconfirmed Quote. Listed for follow-up, never presented as a Quote.

**Report**:
The single final result of one piece of research, written from Claims only.
_Avoid_: output, deliverable, final document

**Cover Sheet**:
The styled first page of a Report.

**Verification Key**:
The one-page explanation of the Verification Statuses that follows the Cover Sheet in every Report.
_Avoid_: legend, methodology page

**Run**:
One execution of the pipeline for one Research Brief. A Run passes through its Stages in order and produces at most one Report.
_Avoid_: job, task, session, request

**Stage**:
One step of a Run. In order: Researching, Organizing, Verifying, Following Up, Writing, Delivered. Following Up is skipped at Quick Depth or when the spend cap is reached.
_Avoid_: phase, step

**Coverage Audit**:
The check, made after Verifying, that grades every section of the Brief Template against that template's own thresholds.
_Avoid_: gap analysis, completeness check

**Coverage Grade**:
The result of the Coverage Audit for one section. One of: Complete, Shallow, Missing.

**Follow-up Brief**:
A single narrow question generated from one gap the Coverage Audit found: a Shallow or Missing section, a Lead, or an unresolved Conflict.
_Avoid_: follow-up prompt, sub-query

**Follow-up Round**:
The one pass in which Follow-up Briefs are sent to the fast Researchers and the resulting Claims are organized and verified. A Run has at most one.
_Avoid_: second pass, iteration, retry

**Depth**:
How thorough a Run is. One of: Quick (no Follow-up Round), Standard (with the Follow-up Round), Max (the Follow-up Round plus the most thorough version of each Native Researcher).
_Avoid_: tier, mode, max switch

**Researcher Deadline**:
The point in the Researching Stage after which a Researcher that has not returned is marked timed out.
_Avoid_: timeout

**Quorum**:
The minimum set of completed Researchers a Run needs to leave the Researching Stage: at least 60% of Enabled Researchers, never fewer than three, including at least one Native Researcher. A Run below Quorum fails without a Report.

**Enabled Researcher**:
A Researcher whose credentials are present and that is switched on, so it takes part in new Runs.
_Avoid_: active model, configured provider

**Search Tool**:
A service that finds pages or fetches their contents. Loop Researchers search with Search Tools; verification reads Sources with them. A Search Tool never produces a Researcher Report.
_Avoid_: search provider, scraper, crawler

**Enabled Search Tool**:
A Search Tool whose credentials are present. Every Enabled Search Tool is used; none is required except the first.

**Resume**:
Continuing a failed Run from the Stage that failed, reusing everything already completed.
_Avoid_: retry, restart

**Rerun**:
Starting a new Run from the Research Brief of an earlier Run. The earlier Run and its Report are unchanged, and the new Run is linked to it.
_Avoid_: retry, redo, regenerate

**Instance**:
One deployment of the pipeline, run by whoever set it up, with its own credentials, Enabled Researchers, Enabled Search Tools, Members, Runs, and Reports. Instances share nothing with each other.
_Avoid_: workspace, tenant, account, org

**Owner**:
The Member who manages an Instance's credentials and settings.
_Avoid_: admin

**Member**:
A person allowed to sign in to an Instance, start Runs, and read its Reports.
_Avoid_: user

**Golden Brief**:
One of a fixed set of invented Research Briefs kept with the project and used to measure the pipeline the same way every time.
_Avoid_: test prompt, benchmark query

**Baseline Run**:
A Run of a Golden Brief with a single Native Researcher, organized and verified like any other Run, used as the comparison point.
_Avoid_: control, single-model run

**Scorecard**:
The measured outcome of one Run: Verified Claims, Verified Quotes, distinct Primary Sources, sections graded Complete, Refuted Claims by Researcher, cost, and duration.
_Avoid_: metrics, stats, quality score

**Fixture Run**:
A Run replayed from saved Researcher Reports instead of live Researchers, used to build and test every Stage after Researching without vendor cost.
_Avoid_: mock run, dry run

**Handoff Block**:
The fixed ten-field section that closes a Product Idea or Competitor Analysis Report and feeds positioning work. Its fields are never renamed or restructured.
_Avoid_: summary block, export

**Client**:
Anything a person talks to in order to start research and receive the result, such as a Slack agent or a Grok Bot. Clients hold the conversation; the pipeline does not.
_Avoid_: bot, front end, trigger

## Relationships

- Every **Research Brief** has exactly one **Research Type** and is built from that type's **Brief Template**
- A **Client** interviews the person, submits a complete **Research Brief**, and receives the result
- Every **Researcher** is either a **Native Researcher** or a **Loop Researcher**
- All **Researchers** in one piece of research receive the same **Research Brief**, verbatim

- Each **Researcher** produces one **Researcher Report**; **Claims** are extracted from **Researcher Reports**
- Duplicate statements across **Researchers** merge into one **Claim** that records every **Researcher** asserting it
- An **Instance** has exactly one **Owner** and any number of **Members**; every **Run** belongs to one **Instance** and records the **Member** and **Client** that started it
- A **Run** has exactly one **Research Brief** and produces zero or one **Report**; a late Researcher never causes a second Report
- A failed **Run** resumes from the **Stage** that failed; completed **Researcher Reports** are reused
- The **Verification Key** states how many **Researchers** completed and names any that did not
- **Claims** from a **Follow-up Round** are organized and verified exactly like any other **Claim**
- Every section of a **Report** shows its **Coverage Grade**; anything still Shallow or Missing is listed in the executive summary
- The **Report** is written from **Claims** only
- Every **Report** opens with a **Cover Sheet**, then a **Verification Key**
- Verified and Corrected **Claims** appear in the **Report** body; Unconfirmed **Facts** appear only with a marker; **Leads** are listed separately; Refuted **Claims** are excluded and logged against the **Researcher** that asserted them
- A **Quote** that is absent from a **Source** read in full is Refuted; a **Quote** whose **Source** could not be read in full is Unconfirmed and becomes a **Lead**
- A **Conflict** is resolved during verification in favor of the **Claim** with the higher **Source Tier** and more recent **Source**

- Every **Golden Brief** has a **Baseline Run**, and the two **Scorecards** are compared
- Nothing kept with the project names a real product, client, employer, or private tool of its author; **Brief Templates**, **Golden Briefs**, and **Fixture Runs** are written for any adopter

## Flagged ambiguities

- "Reliable sources and not hallucination" was split into two tests: **Verification Status** answers whether the Source says it; **Source Tier** answers whether it is the right kind of Source.
- "Verified" is sometimes a tag a Researcher puts on its own statements. Here only verification assigns it, and a Researcher's own tag is ignored.
- "Remove the duplicates" was resolved: duplicates merge into one **Claim** and the agreement is recorded; a **Conflict** is not a duplicate.

- "The user" meant three things: the person who deploys (**Owner**), anyone who signs in (**Member**), and a customer of a hosted service, which does not exist here.
- "Rerun" was split into **Resume** and **Rerun**.
- "Exa" names two things: Exa Search, a **Search Tool**, and Exa Agent, a **Native Researcher**. Say which.
- "Grok" names two things: the model behind a **Loop Researcher**, and Grok Bot, which is a **Client**. Say which.
- "Deep research" was used for both kinds of **Researcher**. Use **Native Researcher** or **Loop Researcher**.
