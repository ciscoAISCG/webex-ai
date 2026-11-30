# Use AI Memory for returning voice callers

## Summary

Use a preference from an earlier eligible call to make the next call more useful. Verify that the simulated customer profile stores the insight, the AI agent applies it, and the human agent can see it in Customer Journey.

## Owner and maintenance

- Proposed owner: Krishna Tyagi
- Maintaining team: FDE Team
- Revalidate tenant eligibility, identity resolution, engine behavior, and retention settings when the deployment changes.

## Applicability

Use this pattern for returning callers on a Webex Contact Center voice route with supported AI Memory and an autonomous AI agent. The example uses a service preference, such as prioritizing the lowest monthly payment. Start with a supported inbound route. Validate any outbound, transferred, or custom-engine route separately.

## Prerequisites

- Tenant and regional eligibility for AI Memory, supported agent and engine, and authorized access to the tenant’s enablement and diagnostic surfaces.
- An eligible voice transcription configuration and a supported language. The lab baseline used English (`en-US`).
- A stable test customer identity, a second unrelated test identity, and an Agent Desktop team with the Customer Journey widget configured.
- Approval for the insight categories, retention and access settings, and any historical seeding. Use future-only enablement for the first proof unless backfill is an explicit requirement.

## Import and test samples

- [Flow Designer voice test export](exports/returning-caller-voice-test.json) routes an inbound call to one autonomous **Virtual Agent V2** activity.
- [AI Memory configuration and test example](settings/ai-memory-test.example.json) provides sample instructions, identity cases, and the order of checks. Configure memory, eligibility, and retention in the target tenant.

1. In Control Hub, go to **Contact Center → Customer Experience → Flows → Manage flows → Import**. Import the export as a new draft in a test tenant.
2. Open **ReturningCallerAgent** and bind a published autonomous agent that is eligible to use AI Memory. Verify transcription, consent, and the supported language. Validate and publish a test version, then bind it to a dedicated test inbound entry point.
3. Place the first call using an approved test identity, capture one synthetic preference, and let the call finish. Verify that the insight is on the expected customer profile before testing recall on the second call.
4. To test the human view, use your existing Journey-enabled rep route or add a local **Queue Contact** activity on the escalation exit. The import sample ends the call after the AI leg. Check the Desktop and AI-agent results separately.

The voice export was checked offline. Target-tenant import and call results need separate verification.

## Architecture and flow

```mermaid
flowchart LR
    A["First eligible call ends"] --> B["Customer insight generated"]
    B --> C["Insight stored on customer profile"]
    C --> D["Next call resolves the same customer"]
    D --> E["AI agent uses relevant preference"]
    D --> F["Human sees context in Customer Journey"]
```

## Implementation

1. **Verify enablement.** Confirm entitlement, regional availability, eligible transcripts, supported engine and language, and the current historical seeding setting. For a future-only test, preserve the seeding configuration and enable memory through the supported regional administration path. Read the saved setting back separately before running the test.
2. **Verify the identity key.** Start with one inbound test route. Follow the customer identity into the Journey lookup and AI agent retrieval. On a campaign extension, verify the actual called customer identity for that route. The configured campaign caller ID identifies the business.
3. **Define how the AI uses memory.** Use relevant, eligible context to skip a repeated question or offer a better next step. Give current corrections priority. Ask one natural clarification when the remembered preference is uncertain. Retrieve current quote, eligibility, or account status from its authorized source.
4. **Create one identifiable insight.** Have the caller state a synthetic preference in call one. Complete the call and confirm that the customer profile shows the new insight and its source after processing.
5. **Exercise a returning call.** Call again using the same test identity after the insight is visible. Ask a related question without stating the preference. Inspect the agent session for memory arrival and check what the agent says. Transfer to a representative and check Customer Journey separately.
6. **Verify the actual route.** Repeat when the first agent transfers to a specialist or when introducing a different engine. Determine from the trace whether the receiving agent retrieves fresh context or receives it from the prior leg.

Example first call. “My priority is the lowest monthly payment, even if the deductible is a little higher.” Example callback. “Is there a better option for me?” A useful response acknowledges the earlier preference and offers to review a higher-deductible option. Current prices and terms still come from the quote service.

### Preserve the customer identity on outbound campaigns

1. **Capture the original called number.** On the campaign flow, compare the trusted dialed destination with the customer number in the campaign record. In the tested route, that destination was `NewContact.DNIS` on the original outbound leg. Before **GoTo Entry Point**, copy it into an Agent Viewable String CAD field such as `outbound_customer_phone`. Carry the same field name and type into the treatment flow and to the rep. Keep the native ANI and DNIS fields intact. Normalize the customer phone number to the format used by its Journey alias, such as E.164, and check that missing or invalid values leave customer history unavailable.
2. **Verify Desktop lookup.** In the outbound team's Desktop layout, set the existing `customer-journey-widget` attribute `cad-variable-lookup` to the exact CAD field name. Retain the current task's `interactionData` binding and the layout's other properties. On a fresh handoff, check the CAD value and confirm that the widget displays the intended customer's profile and prior interaction. In the lab, the original called number resolved the profile. A lookup by the presented campaign ANI returned no match. [Cisco widget properties](https://github.com/CiscoDevNet/cjaas-widgets/blob/main/CustomerJourney/README_VERSION_10.0.0.md#customer-journey-widget-properties)
3. **Verify native AI Memory retrieval.** Check tenant and agent eligibility, then inspect the outbound interaction in AI Agent Studio for the expected incoming `ai_memory` context. On a return call, have the AI use the known preference before the caller repeats it. The layout setting controls Desktop lookup. In a lab campaign trace, Journey context was available before the greeting and a matching `ai_memory` payload appeared in the session. The trace did not expose the exact native lookup alias.
4. **Test new insight creation separately.** Complete an eligible outbound call with transcription enabled and have the test customer state a new synthetic preference. After post-call processing, verify a new insight on the same called-party profile and confirm that the source is that outbound interaction. Then place an authorized return call and test recall without repeating the preference. This remains a separate acceptance check for the outbound route. [Cisco AI Memory eligibility](https://help.webex.com/en-us/article/n3v7ldh)

## Validation

| Scenario | Expected evidence |
| --- | --- |
| First call establishes a preference | A new insight appears on the matching customer profile, linked to the first interaction. |
| Same caller returns | The agent session receives the eligible insight and uses it before the caller repeats it. |
| Human handoff | The representative sees the corresponding customer context in Customer Journey. |
| Outbound campaign captures a new preference | The new insight is on the called customer's profile and links to the completed outbound interaction. A subsequent call receives and uses the insight. |
| Outbound handoff receives an invalid or missing customer number | The representative sees no unrelated profile. Check the widget lookup independently of the AI session's memory. |
| Caller corrects a preference | The AI uses the current correction. Check later insight updates separately. |
| Different identity or unavailable memory | The AI continues with ordinary intake and does not disclose the first caller’s preference. |
| Transfer or engine variant | The intended recipient receives the insight, and repeat questions and stale context are checked on that path. |

## Operations and handoff

Record insight creation, AI retrieval, spoken use, and human display as separate checks. Capture the source call ID and profile update time. Start the callback after the new insight is visible on that profile. If the new preference is missing, compare those timestamps and inspect the AI session for incoming memory before changing the prompt.

## Security and privacy

Use approved types of context. Keep sensitive facts and identifiers out of examples and avoid disclosing remembered details before the use case permits it. Apply the organization’s access and retention rules. Treat a saved preference as context for a conversation and verify authorization separately before any transaction.

## Evidence and outcomes

The FDE voice test enabled future-only memory. One call generated a payment preference, and a later representative saw it in Customer Journey. A returning call's AI agent retrieved and recalled the preference without the caller repeating it. A later transcript also showed the agent using the preference in its first reply to a lower-payment request, with intermittent audio reported on that call. Verify audible use in the target environment. The lab also observed a callback beginning before the new insight finished writing.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Profile has no new insight | Check eligibility, transcription, identity match, and post-call processing. |
| Human sees context, AI repeats intake | Check the callback start time, the AI’s incoming memory data, and the specialist transfer contract. Confirm that the artifact was a customer insight and that the tested agent could access it. |
| Identity data fails on a campaign callback | Check which identity the Journey widget resolves and compare it with the called customer record. |
| Agent repeats outdated information | Check insight age, current caller corrections, and whether the prompt gives current information priority. |

## References

- [Webex Contact Center AI Memory release information](https://help.webex.com/en-us/article/n3v7ldh)
- [Configure Custom Data and Custom Events for AI Agents](https://github.com/WebexCC-SA/FDE-Playbook-Catalog/tree/main/Playbooks/configure-custom-data-custom-events-ai-agents)
- [Post-Call AI Assistant Summary to Customer Journey Data](https://github.com/WebexCC-SA/FDE-Playbook-Catalog/tree/main/Playbooks/post-call-ai-summary-to-jds)
