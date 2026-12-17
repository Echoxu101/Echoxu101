# Technical Recruiting Partner

**An AI-powered recruiting workflow for role calibration, talent mapping, evidence-based sourcing, and outreach preparation.**

I built Technical Recruiting Partner to help recruiters translate a hiring brief into a technical search they can test and refine. It turns public evidence into a shortlist the recruiter can review, then supports personalized outreach drafts and follow-up across roles.

## How it improves the search

- **Calibrate the role and refine the talent map.** Separate must-haves from preferences, then explore alternative job titles, teams, labs, and engineering backgrounds. At each review, the recruiter can sharpen a requirement, explore an adjacent talent pool, or advance the shortlist.
- **Discover talent through public research and open source.** Follow university and lab pages, research papers, and public GitHub repositories and contributions. This surfaces engineers and researchers through the work they publish, build, and maintain.
- **Verify each lead with evidence.** Link fit claims to attributable work and flag what still needs verification. Keep confidence in the evidence separate from the candidate’s fit for the role, so the recruiter can see how much weight to give each match.

## AI Recruiting Workflow

![Six stages from role calibration and talent mapping to evidence review, outreach drafts, recruiting tracking, and daily record sync. Recruiter feedback can revise the role or search map. Daily sync refreshes the same tracker.](https://raw.githubusercontent.com/Echoxu101/technical-recruiting-partner/979cff4ebe205a93eef832f5823ecbfb0e0f0bfa/assets/ai-recruiting-workflow.png)

The recruiter confirms the brief and mapping direction, selects candidates after reviewing the evidence, and reviews outreach drafts before sending.

<details>
<summary>View the six-stage Mermaid workflow and outputs</summary>

```mermaid
flowchart TD
    input(["Job description, hiring requirements, or Boolean query"])
    brief["01 · Talent Search Brief"]
    strategy["02 · Sourcing Strategy"]
    leads["03 · Verified Leads"]
    outreach["04 · Personalized Outreach"]
    tracking["05 · Cumulative Tracking"]
    sync["06 · Daily Record Sync"]

    input --> brief
    brief -->|Confirm requirements| strategy
    strategy -->|Confirm the mapping direction| leads
    leads -.->|Refine the map with evidence| strategy
    strategy -.->|Revisit the role if needed| brief
    leads -->|Recruiter selects candidates| outreach
    outreach -->|Recruiter reviews and sends| tracking
    tracking -->|Authorized daily sync| sync
    sync -.->|Refresh the same tracker| tracking
```

| Stage | What the recruiter gets |
| --- | --- |
| **01 · Talent Search Brief** | A target profile with technical must-haves, preferences, and trade-offs to confirm. |
| **02 · Sourcing Strategy** | A talent map covering target and adjacent roles, teams, companies, labs, and open-source communities. |
| **03 · Verified Leads** | A prioritized shortlist with public evidence, reasons for fit, and gaps to verify. |
| **04 · Personalized Outreach** | Individual Outlook drafts grounded in each selected candidate’s verified work. |
| **05 · Cumulative Tracking** | One Excel tracker across roles, with draft, outreach, reply, and follow-up status. |
| **06 · Daily Record Sync** | Authorized reconciliation of email activity and recruiting status back into the same tracker. |

</details>

## Example

For a hypothetical LLVM backend search, calibrate whether code generation is the core requirement. The talent map can then include compiler teams, performance engineering groups, and relevant open-source projects. A public LLVM contribution that shows backend code-generation work gives the recruiter evidence to assess a candidate with a different title and decide whether to expand that talent pool.

[Back to my GitHub profile](https://github.com/Echoxu101/) · [Project repository](https://github.com/Echoxu101/technical-recruiting-partner)
