# Brief Templates

One file per Research Type. Each file defines the fields a person must supply, the sections the research is organized into, the thresholds the Coverage Audit uses, and the body layout of the Report.

The build turns these files into typed definitions. The Markdown here is the source of truth for wording.

| Research Type | File | Ends with a Handoff Block |
|---|---|---|
| Product idea | [product-idea.md](product-idea.md) | Yes |
| Competitor analysis | [competitor-analysis.md](competitor-analysis.md) | Yes |
| Product or service evaluation | [product-service-evaluation.md](product-service-evaluation.md) | No |
| General topic | [general-topic.md](general-topic.md) | No |

## Field rules

- A required field must hold a value the person supplied or confirmed. Clients ask. They never guess.
- "unknown" and "none" are valid answers where the field says so.
- Every template has an optional `recency_window` field. It defaults to 12 months.

## How a Research Brief is rendered

The service builds the text every Researcher receives in this order.

1. The role line from the template.
2. Each field with its value.
3. The sections, each with its instructions.
4. The source priorities from the template.
5. The output rules below.

## Output rules

These are appended to every Research Brief, word for word. They exist so that Claims can be extracted reliably from any Researcher's report.

```
OUTPUT RULES

1. Organize your report under the section headings given above, in the same order.

2. Put the source URL directly after every factual statement. One statement, one or
   more URLs. Do not collect sources only at the end.

3. Never invent a URL. If you cannot find a source for a statement, write
   NO SOURCE after it.

4. Report every direct quote from a real person in this exact form, on its own lines:

   QUOTE: "the person's exact words, copied character for character"
   AUTHOR: their name or handle
   DATE: the date it was posted, as YYYY-MM-DD, or UNKNOWN
   URL: the page where these exact words appear

5. Only put words inside quotation marks if they appear on the page exactly as
   written. If you are summarizing what someone said, do not use quotation marks.

6. Start every sentence that is your own reasoning, opinion, or recommendation
   with JUDGMENT: and name the statements it rests on.

7. When two sources disagree, report both values with both URLs. Do not pick one.

8. If you could not find something a section asks for, write NOT FOUND and say
   where you looked.

9. Give dates for anything that changes over time, such as prices, funding,
   headcount, and ratings.

10. Leave out filler and general advice. Every sentence should carry a fact,
    a quote, or a judgment.
```

## The Handoff Block

Product idea and competitor analysis Reports end with this block. The writer builds it from Claims after verification. Researchers do not write it.

The ten field names are fixed. Do not rename, reorder, add, or remove them.

```
NICHE: [one line description + maturity: emerging / fragmented / crowded / consolidating]

TOP 5 COMPETITORS: [name + one-line positioning each]

TOP 10 PAIN POINTS:
  1. [pain] - "[user quote]" - [source]
  2. ...

CHOSEN WEDGE: [one paragraph: the underserved segment, the unmet pain, why incumbents can't respond]

ANTI-POSITIONING: [what this product explicitly refuses to be]

V1 FEATURE SHORTLIST: [3-5 launch features, one line each]

SIGNATURE FEATURE CANDIDATE: [the one capability to become known for]

PRICING RECOMMENDATION: [model + price range + rationale, 2-3 lines]

CONTENT ANGLES: [3-5 high-intent content opportunities]

OPEN QUESTIONS: [what must be validated with real customer conversations before building]
```

Three tags may appear inside the block. The pipeline assigns them from Verification Status. A Researcher's own tag is ignored.

| Tag | Assigned to |
|---|---|
| `[VERIFIED]` | Verified and Corrected Claims |
| `[INFERRED]` | Judgments |
| `[ASSUMPTION]` | Unconfirmed Claims |

Every pain point in the block must carry a Verified or Corrected Quote and its Source. A pain point with only Leads behind it is listed under OPEN QUESTIONS.
