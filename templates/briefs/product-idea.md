# Product idea

For testing an idea before building it. The research finds who already serves this market, where they are weak, what real users complain about, and where a new entrant could differentiate.

## Role line

```
You are a senior competitive intelligence analyst. Your client is deciding whether
and how to build a new product. Produce a decision-grade analysis of the market
below: who serves it, exactly where they are weak, and how a new entrant should
differentiate.
```

## Fields

| Field | Required | What to supply |
|---|---|---|
| `product_idea` | Yes | One or two paragraphs. What it does, who it is for, and the main job it performs. Include how it is sold and delivered if that is decided. |
| `niche` | Yes | The market or category in one line. |
| `target_customer` | Yes | Role, context, and size of the customer you have in mind. A best guess is fine. |
| `geography` | Yes | Primary markets. Note any language limits. |
| `price_hypothesis` | Yes | Expected price range and billing model, or "unknown". |
| `known_competitors` | Yes | Any you already know, or "none". Include informal substitutes such as spreadsheets, community groups, or agencies. |
| `recency_window` | No | How old a user quote may be. Defaults to 12 months. |

## Source priorities

```
Prefer primary sources: competitor websites, pricing pages, changelogs, review
sites, app store listings and reviews, community forums and discussion boards
where these customers gather, launch directories, and funding databases.
```

## Sections

| Key | Title | What to find |
|---|---|---|
| `market-landscape` | Market landscape | The 5 to 10 established players, with what each does, rough size, ownership or funding, and years in market. The 5 to 10 newer challengers from the last 3 years. The substitutes customers use today, including manual workarounds and doing nothing. Classify each as leader, challenger, niche specialist, or substitute. Say whether the market is emerging, fragmented, crowded, or consolidating. |
| `feature-teardown` | Product and feature teardown | A feature matrix across the top 6 to 8 competitors. Separate what nearly everyone has, what only one or two have, and what nobody has. Cover core workflow, integrations, platforms, and onboarding effort. |
| `pricing` | Pricing and packaging | For each top competitor, every tier with its actual price, the billing model, and what each tier unlocks. Free tiers, trials, discounts, and hidden costs. Which price points or billing models nobody in the market uses. |
| `positioning` | Positioning and messaging | For each top competitor, the homepage headline, the category they claim, the customer they name, and their proof points. Where competitors cluster and which position is empty. Overused category language. |
| `voice-of-customer` | Voice of customer | Recurring complaints from low-rated reviews and community threads, per competitor. What users consistently praise. Feature requests that keep appearing. The users' own words, as quotes with author, date, and URL. A ranked top 10 pain point list, scored by how often and how strongly each appears. |
| `distribution` | Distribution | How each top competitor acquires customers. Which search topics each one owns and which are undefended. App store and directory presence. Communities, newsletters, and associations where these customers gather and no competitor is present. |
| `momentum` | Momentum and risk | Funding, acquisitions, leadership changes, and layoffs. Release cadence over the past 12 months. Signs of decline. Which newer entrants are growing fastest and why. Any well-funded company likely to enter. |
| `gaps` | Gaps and differentiation | A matrix of the top 10 pain points against feature coverage. Three to five ways a new entrant could differentiate, each with the underserved segment, the pain it addresses, why incumbents will not respond, and its main risk. One recommended approach. What the product should refuse to be. |
| `feature-ideas` | Feature ideas | Twelve to fifteen feature concepts. Each one names the pain point it solves, the evidence for that pain, and why competitors lack it. Group them into what must ship first, quick additions, and longer-term advantages. Name two or three candidates for the one capability the product becomes known for. |

The voice of customer section matters most. It feeds the pain point list, the feature ideas, and the Handoff Block.

## Coverage thresholds

Counts use Verified and Corrected Claims only.

| Section | Complete | Shallow | Missing |
|---|---|---|---|
| `market-landscape` | 5 or more players, each with a Fact for what they do | 2 to 4 | Fewer than 2 |
| `feature-teardown` | 4 or more competitors with 5 or more feature Facts each | At least 2 competitors with any feature Facts | Otherwise |
| `pricing` | A price Fact from a Primary Source for 4 or more competitors | 1 to 3 | None |
| `positioning` | A headline or value proposition Fact for 4 or more competitors | 1 to 3 | None |
| `voice-of-customer` | 10 or more Quotes inside the recency window, across 5 or more pain points and 3 or more sites | 3 to 9 Quotes | Fewer than 3 |
| `distribution` | Channel Facts for 3 or more competitors | 1 or 2 | None |
| `momentum` | 5 or more dated Facts from the past 12 months | 1 to 4 | None |
| `gaps` | 3 or more Judgments from 2 or more Researchers, each resting on Claims that passed | 1 or 2 | None |
| `feature-ideas` | 8 or more Judgments, each tied to a pain point that has a Quote | 3 to 7 | Fewer than 3 |

## Report body

The sections above, in the order listed, followed by the Handoff Block.
