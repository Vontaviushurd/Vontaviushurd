# AI Real-Estate Receptionist Architecture

## Workflow overview

```mermaid
flowchart TD
    A[Incoming Caller] --> B[AI Receptionist]
    B --> C{Buyer or Seller Need}
    C --> D[Buyer Consultation]
    C --> E[Listing Consultation]
    C --> F[Callback Request]
    C --> G[Property Valuation Request]
    D --> H[Cal.com Availability]
    E --> H
    H --> I[Book Available Appointment]
    I --> J[Connected Calendar]
    F --> K[Follow-Up Queue: To Be Validated]
    G --> K
    B -. CRM contact workflow pending validation .-> L[Zoho CRM]
```

This diagram represents the intended workflow. The Cal.com booking and calendar placement path has been successfully simulation-tested. The Zoho CRM contact-creation path is configured but not yet confirmed through an end-to-end test. Callback and valuation request routing also require separate validation.

## Component status

| Component | Current evidence |
|---|---|
| AI receptionist | Built and simulation-tested |
| Buyer and seller inquiry handling | Included in simulated workflow; live-call validation pending |
| Cal.com scheduling | Successfully tested in simulation |
| Calendar event placement | Successfully tested in simulation |
| Callback request routing | Validation pending |
| Property valuation request routing | Validation pending |
| Zoho CRM contact creation | Setup completed; end-to-end test pending |
| Live telephony | Not deployed; phone number not connected |

## System boundaries
- Cal.com is used for appointment availability and booking.
- Confirmed simulated appointments appear on the connected calendar.
- Zoho CRM is the intended destination for real-estate contact records.
- Do not route real-estate lead data into the agency's HubSpot CRM.
- The voice-agent platform, telephony provider, and any middleware should be added to this document only after their actual use is confirmed.

## Deployment gate
Before describing the receptionist as live or production-ready, verify a real inbound call, caller experience, appointment booking, calendar placement, CRM contact creation, callback and valuation routing, failure handling, privacy disclosures, and human escalation.
