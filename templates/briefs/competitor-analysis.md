# Competitor analysis

For a product that already exists. The research examines its competitors and shows where the product is ahead, behind, and exposed.

## Role line

```
You are a senior competitive intelligence analyst. Your client runs the product
below and needs a decision-grade view of its competitors: what each one offers,
what it charges, what its users complain about, and where the client's product
is ahead, behind, or exposed.
```

## Fields

| Field | Required | What to supply |
|---|---|---|
| `product` | Yes | The product's name, URL, and one paragraph on what it does and who uses it. |
| `niche` | Yes | The market or category in one line. |
| `target_customer` | Yes | Role, context, and size of the customer the product serves. |
| `geography` | Yes | Primary markets. Note any language limits. |
| `known_competitors` | Yes | The competitors you already track, or "none". |
| `focus` | No | Anything to weight more heavily, such as pricing, a feature area, or one competitor. |
| `recency_window` | No | How old a user quote may be. Defaults to 12 months. |

## Source priorities

Same as the product idea template.

## Sections

This type uses the same nine section keys as [product-idea.md](product-idea.md), so Reports of both types line up. Seven sections are unchanged. Two are reframed around the existing product.

| Key | Title | What changes |
|---|---|---|
| `market-landscape` | Market landscape | Unchanged. Include the client's product in the classification. |
| `feature-teardown` | Product and feature teardown | Add the client's product as a column in the feature matrix. |
| `pricing` | Pricing and packaging | Add the client's product to the comparison. |
| `positioning` | Positioning and messaging | Place the client's product on the same map as its competitors. |
| `voice-of-customer` | Voice of customer | Collect complaints and praise for the client's product as well as its competitors. Keep them separate. |
| `distribution` | Distribution | Unchanged. |
| `momentum` | Momentum and risk | Unchanged. |
| `gaps` | Gaps and exposure | Where the client's product is ahead, where it is behind, and which competitor is best placed to take its customers. One recommended response. |
| `feature-ideas` | Moves to make | Eight to twelve concrete moves across product, pricing, and messaging. Each one names the evidence behind it. |

## Coverage thresholds

Same as the product idea template, with one addition. `voice-of-customer` is Complete only if at least 3 of its Quotes are about the client's product.

## Report body

The sections above, in the order listed, followed by the Handoff Block. In the Handoff Block, CHOSEN WEDGE describes the recommended response and V1 FEATURE SHORTLIST lists the first moves to make.
