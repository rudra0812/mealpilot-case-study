# MealPilot · One dinner plan for a group

[Open MealPilot](https://mealpilot-one.vercel.app/) · Product case study · Read-only discovery

A group dinner request mixes headcount, dietary needs, availability and budget. MealPilot turns the request into an editable brief and looks for one restaurant that can serve the group.

![Which plan fits five people?](docs/overview.svg)

## Try the decision logic

> Five people, two vegetarian meals, delivery by 8 pm, ₹1,800 total.

This fictional request illustrates the boundary between language understanding and deterministic checks.

```mermaid
flowchart TD
  A[Group request] --> B[Model extracts a draft brief]
  B --> C{Group confirms constraints?}
  C -->|Edit| B
  C -->|Confirm| D[Read restaurant and menu data]
  D --> E{Check counts, budget and eligibility}
  E -->|No fit| F[Revisit the brief]
  E -->|Fits| G[Rank single-restaurant plans]
  G --> H[Review items and price]
```

| Example choice | Decision | Reason |
| --- | --- | --- |
| ₹1,650 with one vegetarian meal | Reject | One diner has no suitable meal. |
| ₹1,920 with two vegetarian meals | Reject | The total exceeds the group budget. |
| ₹1,750 with two vegetarian meals | Review | Verify availability, fees and arrival time before committing. |

## System boundaries

- **Next.js, TypeScript and Tailwind CSS** support editing and review.
- **Model extraction** interprets the request. Application code checks quantities, dietary constraints, budget and eligibility. Missing allergen information requires confirmation with the restaurant.
- **Server-side Swiggy integration** supplies discovery data. Production sessions use encrypted Redis storage.

## Scope

The public release candidate supports planning and read-only discovery. It cannot change a cart, apply coupons, collect payment or place an order. The figures above are examples, not live quotes.
