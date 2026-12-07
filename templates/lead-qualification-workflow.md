# Lead Qualification Workflow Template (HubSpot)

A lead status lifecycle and the workflows that move it automatically, so reps always know who to call next and managers can trust the numbers.

## Lead status lifecycle

```mermaid
flowchart LR
  A[New]:::g --> B[Attempting to contact]:::g --> C[Connected]:::g --> D[Qualified]:::g --> E[Deal created]:::g
  B --> F[Unresponsive]:::g --> G[Nurture]:::g
  C --> H[Not a fit]:::g
  classDef g fill:#0b1f3a,stroke:#FF7A59,color:#fff;
```

| Status | Meaning | Set by |
|---|---|---|
| New | Created, not yet worked | Workflow on create |
| Attempting to contact | At least one call or email logged | Workflow on first activity |
| Connected | Two-way conversation happened | Rep or call outcome |
| Qualified | Meets fit criteria and wants a call | Rep |
| Unresponsive | 6 attempts over 14 days, no reply | Workflow |
| Nurture | Not ready now; marketing follows up | Workflow |
| Not a fit | Outside your ideal customer profile | Rep |

## Workflows

### 1. Assign and alert
- **Trigger:** contact created with lifecycle stage = Lead
- **Actions:** rotate the owner among the sales team → set lead status = New → create a "Call within 1 hour" task → send an internal notification

### 2. First touch
- **Trigger:** a call, email or meeting is logged on a contact with lead status = New
- **Action:** set lead status = Attempting to contact

### 3. Attempt counter
- **Trigger:** a call is logged with outcome = No answer or Left voicemail
- **Actions:** add 1 to the "Contact attempts" property; if attempts ≥ 6 and days since created ≥ 14, set lead status = Unresponsive

### 4. Qualified → deal
- **Trigger:** lead status = Qualified
- **Actions:** create a deal in the sales pipeline (stage: Discovery booked) → associate the contact and company → set lifecycle stage = SQL

### 5. Unresponsive → nurture
- **Trigger:** lead status = Unresponsive
- **Actions:** wait 7 days → set lead status = Nurture → enrol in a monthly newsletter list

## Fit criteria (edit to your ICP)

- Company size in your target range
- Role is a decision maker or influencer
- Has a current problem you solve, with a timeline under 6 months

---

<sub>Template by <a href="https://guidexcrm.com">GuidexCRM Solutions</a> · Need it set up in your portal? <a href="https://guidexcrm.com/book-a-call/">Book a Strategy Call</a></sub>
