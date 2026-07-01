# Clearpath — Personal Finance Command Center

A personal finance tracker built to manage credit card debt, loans, and income with a focus on strategic payoff planning.

## Why I built this

I was juggling four credit cards, a car loan, and irregular bonus income, and wanted a single place to see everything, plan payoff strategy using the avalanche method (highest interest first), and simulate "what if" scenarios before committing real money to a payment. Off-the-shelf budgeting apps didn't let me model custom payoff scenarios or log ad-hoc extra payments the way I needed, so I built my own.

## Features

- **Dashboard** — total debt, blended credit utilization, monthly interest cost, and a projected debt-free date at a glance
- **Credit card tracking** — balance, limit, APR, and utilization with a visual 30%-utilization target marker
- **Payment logging** — log individual payments against any account (including extra payments beyond the scheduled amount) with automatic balance updates
- **Loan tracking** — balance, APR, and scheduled payments for car loans or other fixed-payment debt
- **Income & budget** — track base income, recurring expenses, and one-off bonus income
- **Savings goals** — separate progress tracking for savings targets alongside debt payoff
- **Avalanche payoff planner** — automatically orders debt by interest rate and shows a month-by-month payoff timeline
- **"What if" simulator** — model one-time extra payments or recurring payment changes and instantly see the impact on payoff timeline and interest saved
- **AI-powered scenario planning** — ask natural language questions like *"what if I paid an extra $300 to my highest interest card every month?"* and get a calculated, personalized answer using the Anthropic API
- **Monthly snapshots** — save a snapshot of total debt each month to visualize the trend over time

## Tech stack

- Vanilla JavaScript, HTML, CSS — no frameworks, no build step
- Client-side persistence via browser storage
- Anthropic Claude API for natural language financial scenario planning
- Fully responsive, single-file architecture

## What I learned

Building this taught me a lot about state management without a framework, designing an amortization calculator from scratch (avalanche method payoff math), and the practical realities of browser security — CORS restrictions, API key handling, and the tradeoffs between local files, static hosting, and backend proxies for AI-powered features.

## Note on the AI features

The AI scenario planner calls the Anthropic API directly. To run the AI chat feature locally, you'll need your own Anthropic API key and a simple backend proxy (browsers block direct API calls with embedded keys for security reasons). The core finance tracking, payoff calculator, and simulator all work fully client-side with no key required.

## Screenshots

*Add screenshots of your Dashboard, Payoff Planner, and AI Simulator here*

---

Built by Brian Chung
