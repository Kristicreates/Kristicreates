# Capital Academy

[Launch the interactive public demo](https://capital-academy-demo.belug4h.chatgpt.site)

## Product overview

Capital Academy is a mobile-first educational application designed to make economics, investing, and trading fundamentals approachable in a 90-day, self-paced learning journey. The experience combines short lessons, knowledge checks, simulations, and reflection rather than treating simulated profit as a measure of competence.

![Public dashboard with synthetic data](../images/capital-academy-dashboard.jpg)

## Product and delivery approach

- Scoped the initial release around a complete curriculum, a practical market lab, two fictional portfolios, a journal, optional shared progress, and personalisation.
- Chose an elegant, responsive dark-and-gold interface with configurable themes and dashboard widgets.
- Used AI-assisted implementation and reviewed functional flows including lesson completion and the demo reset behaviour.
- Separated the public portfolio demonstration from the authenticated production application to protect its users' records.

## Implementation

| Area | Approach |
|---|---|
| Frontend | React and TypeScript, responsive CSS |
| Private application | Vinext, Cloudflare Workers, account-based authentication, D1 persistence |
| Public demo | Static Vite build, isolated from production, in-memory state only |
| Financial simulation | Deterministic synthetic asset prices and fictional order records; no brokerage integration |
| Study mentor | Structured prompts for external AI assistants; no embedded paid API |

![Public demo's interactive market lab](../images/capital-academy-lab.jpg)

## Privacy and scope

The public build includes no private user accounts, journals, real balances, production database bindings or production API endpoints. Demo changes disappear when the page reloads. It is not a broker, does not execute real orders, and does not provide live market prices. The authenticated private workspace is not part of this public showcase.

## What to explore

1. Complete a lesson and answer its knowledge check.
2. Change the assumptions in the Market Lab.
3. Create a fictional order in a demo portfolio.
4. Explore themes and the shared-progress view populated with sample data.

This project demonstrates product scoping, requirements definition, risk-aware design, educational workflows and AI-assisted development. It is an educational application, not financial advice or a promise of investment returns.
