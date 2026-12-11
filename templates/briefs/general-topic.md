# General topic

For any research question that does not fit the other three types.

## Role line

```
You are a careful research analyst. Answer the question below from primary and
well-established sources. Separate what is known from what is disputed, and say
what could not be determined.
```

## Fields

| Field | Required | What to supply |
|---|---|---|
| `question` | Yes | The question, in one or two sentences. |
| `scope` | Yes | What to include and what to leave out. |
| `purpose` | Yes | What you will do with the answer. This sets the level of detail. |
| `geography` | No | Regions that matter, or "any". |
| `known_sources` | No | Sources you already trust or distrust on this topic. |
| `recency_window` | No | How old a source may be. Defaults to 12 months for anything that changes over time. |

## Source priorities

```
Prefer primary sources: original data, official publications, peer-reviewed work,
and first-hand accounts. Use established reporting for context. Treat undated
pages and pages with no named author as weak sources.
```

## Sections

| Key | Title | What to find |
|---|---|---|
| `background` | Background | The minimum a reader needs to follow the rest. Definitions and how we got here. |
| `current-state` | Current state | What is true now, with dates. |
| `evidence` | Evidence | The strongest facts and data bearing on the question, each with its source. |
| `disagreements` | Disagreements | Where credible sources disagree, who holds each position, and what each rests on. |
| `open-questions` | Open questions | What could not be determined and what it would take to find out. |
| `takeaways` | Takeaways | A direct answer to the question, with the reasoning and the confidence it deserves. |

## Coverage thresholds

Counts use Verified and Corrected Claims only.

| Section | Complete | Shallow | Missing |
|---|---|---|---|
| `background` | 3 or more Facts | 1 or 2 | None |
| `current-state` | 5 or more dated Facts inside the recency window | 1 to 4 | None |
| `evidence` | 8 or more Facts, at least half from Primary Sources | 3 to 7 | Fewer than 3 |
| `disagreements` | Every Conflict found is described with both positions, or no Conflict was found | Some Conflicts are not described | Not applicable |
| `open-questions` | At least 1 entry, or a statement that none remain | Not applicable | Empty |
| `takeaways` | Judgments from 2 or more Researchers, each resting on Claims that passed | From 1 Researcher | None |

## Report body

The sections above, in the order listed. The executive summary opens with the direct answer.
