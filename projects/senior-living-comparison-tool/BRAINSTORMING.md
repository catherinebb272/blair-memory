# Senior Living Cost Comparison Tool

## Problem Statement
Families researching senior living options face one overwhelming question: **"How much will this cost?"** The friend's business (senior living broker) confirms cost is the #1 concern.

Existing tools are either:
- Lead-generation for referral brokers (biased toward placement)
- Paper worksheets (low-tech, not adjustable)
- Government Medicare/Medicaid tools (bureaucratic, not comparative)

## Core Concept
A self-contained digital tool (HTML/JS) with sliders that lets families input and compare:
- In-home care costs (hours, rates, frequency)
- Various facility pricing models (à la carte vs. tiered)
- Subjective priorities (food, social, independence, safety)

Outputs a side-by-side comparison to help families make informed decisions.

## Key Features

### Numeric Inputs (Sliders)
- Home costs: property tax, utilities, maintenance, insurance
- In-home care: hours/day or hours/week, hourly rate, private vs. agency
- Facility base rates: base rent, levels of care, add-on fees
- One-time costs: deposits, home modifications, move-in fees
- Location adjustments (optional)

### Pricing Model Flexibility
- **À la carte**: each service priced separately
- **Tiered**: base rate + add-ons (memory care uplift, medication management, etc.)
- Must allow flexible input per program — no hardcoded pricing

### Subjective Priorities (Weighted Sliders)
- Food quality
- Social life / community
- Independence / autonomy
- Safety / medical access
- Proximity to family

### Output
- Side-by-side cost comparison
- Visual chart
- Priority-weighted recommendation

## Product Format (for Etsy)
- Self-contained HTML file (single download, opens in browser)
- No login, no hosting, no backend required
- Price point: $15–25

## Why It Works
- Friend's business confirms demand
- Paper worksheets exist because nothing digital works well
- Referral brokers charge families thousands; this is a fraction
- Clean design = competitive advantage

## Open Questions
- How to handle the pricing model complexity in UI?
- Should state-specific Medicaid/waiver info be bundled?
- What's the target skill level for buyer (will they enter their own numbers)?
- Marketing angle: "the tool I wish I had" vs. professional framing

## Next Steps
- Sketch UI logic / input structure
- Define the math model
- Consider mockup or prototype
- Validate pricing (what does Etsy pay for this?)

---

*Created: 2026-12-11*
*Source: Catherine BB (Etsy digital products expansion)*