# Product or service evaluation

For choosing between products, services, or vendors. The research finds the real options, checks them against what you need, and reports what their users say.

## Role line

```
You are an independent analyst helping a buyer choose. Find the real options for
the need below, check each one against the buyer's requirements using primary
sources, and report what current users say about them. You have no stake in which
option wins.
```

## Fields

| Field | Required | What to supply |
|---|---|---|
| `need` | Yes | What you need the product or service to do, and for whom. |
| `candidates` | Yes | Options you are already considering, or "none". |
| `must_haves` | Yes | Requirements an option has to meet. |
| `constraints` | Yes | Budget, platform, region, team size, or "none". |
| `deal_breakers` | No | Anything that rules an option out. |
| `recency_window` | No | How old a user quote may be. Defaults to 12 months. |

## Source priorities

```
Prefer primary sources: each vendor's own product, pricing, documentation, status,
and changelog pages; review sites and app stores; community forums where current
users discuss the product. Treat vendor comparison pages and affiliate roundups
as weak sources.
```

## Sections

| Key | Title | What to find |
|---|---|---|
| `options` | Options | Every credible option, including the listed candidates. One line on what each is and who it suits. Say which were ruled out early and why. |
| `fit` | Fit against requirements | A matrix of options against each must-have and constraint. Each cell is yes, no, or partial, with its source. |
| `cost` | Pricing and total cost | Every tier with its price, what it includes, and what costs extra. The realistic total for the buyer's situation. |
| `user-experience` | What users say | Recurring praise and complaints per option, as quotes with author, date, and URL. |
| `reliability` | Reliability and support | Outage history, support channels and response, release cadence, and any sign the product is being wound down. |
| `risks` | Risks | Lock-in, data export, contract terms, security or compliance gaps, and dependence on a single company. |
| `recommendation` | Recommendation | The best fit and the runner-up, with the reasons and what would change the answer. |

## Coverage thresholds

Counts use Verified and Corrected Claims only.

| Section | Complete | Shallow | Missing |
|---|---|---|---|
| `options` | 4 or more options with a Fact for what each is | 2 or 3 | Fewer than 2 |
| `fit` | Every must-have has a Fact for every shortlisted option | More than half of the cells | Otherwise |
| `cost` | A price Fact from a Primary Source for every shortlisted option | At least one option | None |
| `user-experience` | 3 or more Quotes inside the recency window for every shortlisted option | Quotes for at least one option | None |
| `reliability` | 2 or more Facts for every shortlisted option | Facts for at least one option | None |
| `risks` | 1 or more Facts for every shortlisted option | Facts for at least one option | None |
| `recommendation` | Judgments from 2 or more Researchers, each resting on Claims that passed | From 1 Researcher | None |

## Report body

The sections above, in the order listed. The executive summary opens with the recommended option and the runner-up.
