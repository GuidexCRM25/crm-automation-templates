# HubSpot B2B Sales Pipeline Template

A clean, seven-stage deal pipeline we use as a starting point for B2B service and SaaS teams. Rename stages to match how your buyers actually buy. Don't add stages just to track activity.

## Stages

| # | Stage | Win probability | Enter when… | Exit criteria |
|---|---|---|---|---|
| 1 | Discovery booked | 10% | A qualified lead books a first call | Call held and need confirmed |
| 2 | Needs confirmed | 20% | Problem, budget owner and timeline are known | Decision maker identified |
| 3 | Solution presented | 40% | Proposal or demo delivered | Buyer asks for pricing or scope |
| 4 | Proposal sent | 60% | Quote sent from HubSpot | Verbal yes or redlines received |
| 5 | Negotiation | 80% | Terms being agreed | Contract signed |
| 6 | Closed won | 100% | Signed and paid | Hand-off to onboarding |
| 7 | Closed lost | 0% | Buyer said no or went silent 30+ days | Loss reason recorded |

## Required properties

| Property | Type | Required at stage |
|---|---|---|
| Deal source | Dropdown (Inbound, Outbound, Referral, Partner, Event) | Discovery booked |
| Decision maker | Associated contact | Needs confirmed |
| Budget range | Dropdown | Needs confirmed |
| Target close date | Date | Solution presented |
| Loss reason | Dropdown (Price, Timing, Competitor, No decision, Not a fit) | Closed lost |

Make these **required on stage change** in pipeline settings, so reports stay trustworthy.

## Automations

- **Stalled deal alert:** if a deal sits in one stage for more than 14 days, create a task for the owner.
- **Proposal follow-up:** 3 days after "Proposal sent", create a follow-up task if there's no new activity.
- **Closed won hand-off:** create an onboarding ticket and notify the delivery lead.
- **Closed lost nurture:** enrol the primary contact in a 90-day check-in sequence.

## Reports to build on day one

1. Deal pipeline by stage (count and amount)
2. Win rate by deal source
3. Average days in stage
4. Closed lost by loss reason

---

<sub>Template by <a href="https://guidexcrm.com">GuidexCRM Solutions</a> · Need it set up in your portal? <a href="https://guidexcrm.com/book-a-call/">Book a Strategy Call</a></sub>
