# Safeguards and Validation

## Operating principle
Autonomy should increase only after a workflow demonstrates reliable behavior within a narrow, clearly defined scope. Human oversight is a system requirement, not an optional fallback.

## Permission levels
| Level | Capability | Approval requirement |
|---|---|---|
| 1. Observe | Review permitted public information or user-provided material | Scope and access must be authorized |
| 2. Analyze | Summarize, classify, and identify possible next steps | Human reviews material conclusions |
| 3. Draft | Prepare comments, messages, posts, or CRM notes | Human approval before use |
| 4. Record | Create or update an approved CRM record | Defined qualification criteria and correct CRM |
| 5. Act externally | Publish, message, schedule, or make commitments | Explicit human approval unless a narrowly scoped action has separately been authorized and tested |

No workflow should silently move from drafting to external action.

## Data handling
- Use only information that is public and permitted for the intended purpose, or information the user is authorized to provide.
- Do not bypass platform restrictions, access controls, or rate limits.
- Minimize personal data and retain only what is necessary.
- Keep personal-brand, agency, and real-estate records separated.
- Never include credentials, tokens, private messages, client records, or sensitive contact details in public project files.
- Use synthetic or redacted examples in testing and demonstrations.

## Validation plan
For each proposed workflow, record:
- Trigger and source of information.
- Required permissions and connected account.
- Classification or decision criteria.
- Expected output and destination.
- Human approval point.
- Success criteria.
- Failure and escalation behavior.
- Test date and evidence, with sensitive information removed.

### Minimum test cases
1. Relevant agency signal is correctly identified and routed for review.
2. Irrelevant signal is rejected rather than entered into a CRM.
3. Personal-brand content is not routed into agency or real-estate systems.
4. Real-estate inquiry is routed to Zoho, not HubSpot.
5. No public comment or message is sent without the required approval.
6. Follow-up timing respects the operating rule and opt-out status.
7. Failed or ambiguous processing is surfaced for human review rather than silently treated as complete.

## Known limitations
- The architecture is experimental and staged.
- The complete multi-agent workflow has not been verified as one deployed production system.
- Direct integrations and automated data transfers must be confirmed individually.
- Classification accuracy, duplicate handling, audit logging, and failure recovery require testing before operational reliance.
- Tool capabilities and platform policies may change.

## Release gate
Do not describe a workflow as production-ready until its permissions, end-to-end behavior, data boundaries, approval controls, and failure handling have been tested and documented. Public portfolio claims must match the evidence available at the time of publication.
