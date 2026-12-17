# Technical Recruiting Partner

I built Technical Recruiting Partner to make technical sourcing more systematic. It helps a recruiter turn a hiring brief into a search plan, a shortlist backed by public evidence, and personalized outreach drafts.

## How the workflow works

Start with a job description or hiring brief. Capture the role, seniority, location, must-have skills, and the types of experience that could transfer into the role.

```mermaid
flowchart TD
    A["Calibrate the hiring brief"] --> B["Map the talent pool"]
    B --> C["Review evidence-backed leads"]
    C --> D{"Recruiter approves the shortlist?"}
    D -->|Refine the search| B
    D -->|Approve| E["Draft personalized outreach"]
    E --> F["Update the recruiting tracker"]
```

The recruiter reviews each stage, confirms the direction, and can revise the search before moving forward.

| Stage | What the recruiter gets |
| --- | --- |
| **Role calibration** | A target profile that distinguishes must-haves from preferences and identifies adjacent experience worth considering. |
| **Sourcing strategy** | A map of relevant companies, teams, labs, and open-source communities, with search terms to test. |
| **Lead review** | A prioritized shortlist with a public source for each lead, a short rationale, and gaps to verify. |
| **Outreach drafts** | For recruiter-selected leads, a tailored draft tied to specific work the recruiter can verify and reference. |
| **Tracking** | One view across roles for recording drafts, outreach, and confirmed responses. |

## Example

Imagine hiring for an LLVM backend role. The recruiter and hiring manager first agree on what counts as relevant code-generation experience. The search can then surface a performance engineer whose public LLVM contributions demonstrate that work, even if their job title says nothing about compilers. The recruiter reviews that evidence and decides whether to move the lead forward.

[Back to my GitHub profile](https://github.com/Echoxu101/)
