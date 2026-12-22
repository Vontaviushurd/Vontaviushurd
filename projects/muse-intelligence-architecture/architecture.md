# Muse Intelligence Architecture

## Logical system design
The architecture is intentionally modular. Each assistant has a defined purpose, while the human operator remains the decision owner.

```mermaid
flowchart TD
    H[Human Operator] --> C[ChatGPT: Strategic HQ]
    H --> M[Muse: Personal-Brand Assistant]
    H --> CW[Claude Cowork: Research and Deep Work]
    H --> G[Grok: Experimental Chief-of-Staff]
    C <--> M
    C <--> CW
    C <--> G
    M --> R{Opportunity or Content Signal}
    G --> R
    CW --> R
    R --> Q[Human Review and Qualification]
    Q -->|Agency opportunity| HB[HubSpot: Agency CRM]
    Q -->|Real-estate opportunity| Z[Zoho CRM: Real-Estate CRM]
    Q -->|Content or research| W[Approved Work Queue]
    HB <--> MK[Make: Primary Agency Automation]
    W --> H
```

This is a logical responsibility map, not a verified network diagram of live API connections. The arrows represent intended information and workflow relationships, not necessarily automated data transfer.

## Component responsibilities
| Component | Intended responsibility | Boundary |
|---|---|---|
| ChatGPT | Strategic planning, synthesis, and decision support | Does not independently authorize external actions |
| Muse | Personal-brand content support and selected operational assistance | Scope depends on configured capabilities and permissions |
| Claude Cowork | Research, analysis, and substantial work on approved materials | Operates within explicitly granted access |
| Grok | Experimental monitoring and chief-of-staff support | Experimental; outputs require review |
| Make | Primary agency workflow automation | Use only for configured, tested scenarios |
| Zapier | Secondary automation option | Not assumed to be active in every workflow |
| HubSpot | Agency CRM | Do not route personal or real-estate records here |
| Zoho CRM | Real-estate CRM | Keep separate from agency CRM |

## Opportunity signal flow
```mermaid
flowchart TD
    A[Permitted Public Signal or User Input] --> B[Capture Relevant Context]
    B --> C[Classify Intent and Business Context]
    C --> D[Assess Fit and Next-Step Value]
    D --> E{Human Review}
    E -->|Not relevant| F[Discard or Retain Minimal Context]
    E -->|Content or research| G[Prepare Draft or Brief]
    E -->|Qualified agency lead| H[HubSpot]
    E -->|Qualified real-estate lead| I[Zoho CRM]
    G --> J[Human Approval]
    H --> J
    I --> J
    J --> K[Approved Follow-Up or Action]
```

## Data boundaries
- Personal-brand activity is distinct from agency prospecting.
- Agency contacts and deals belong in HubSpot.
- Real-estate contacts and opportunities belong in Zoho CRM.
- Do not copy records between systems without a defined business reason and appropriate permission.
- Use synthetic examples in demonstrations and public documentation.

## Integration status
The system is being developed as a staged operating model. No direct Muse-to-HubSpot, Muse-to-Zoho, or universal assistant-to-assistant integration is assumed. Before describing any connection as operational, record the specific integration, permissions, trigger, destination, and a successful end-to-end test.

## Design rationale
The architecture favors bounded roles, explicit ownership, minimal data movement, and human approval over unrestricted autonomy. This reduces the risk of misrouted leads, unauthorized public engagement, duplicate work, and unsupported claims about what an agent has completed.
