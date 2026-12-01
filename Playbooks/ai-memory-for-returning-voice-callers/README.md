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

### Configure the same customer identity in both directions

1. **Enable AI Memory and transcription.** Enable AI Memory for the eligible Contact Center organization through its supported administration path and verify the saved setting. Verify that the published agent, voice engine and language are supported and that transcription is enabled on both test routes. Check availability in the target region. [Cisco AI Memory enablement guidance](https://help.webex.com/en-us/article/nv7abhz)
2. **Verify one customer profile.** In the organization's configured Journey workspace, resolve the test mobile as an E.164 phone alias, such as `+12025550100`. If the customer also has a CRM customer ID, verify it resolves to the same Journey Person ID. Use the original caller's ANI on inbound. Use the original called number on an outbound campaign. The campaign's presentation ANI is the business number. [Cisco Journey identity setup](https://developer.webex.com/webex-contact-center/docs/journey-getting-started)
3. **Carry the called number to Agent Desktop when needed.** If the outbound widget opens the business number or fails to find the customer, open the original campaign flow in Flow Designer. Compare `NewContact.DNIS` with the called number in the campaign record. This field held the original customer number in the verified lab route. Before **GoTo Entry Point**, use **Set Variable** to copy the verified destination to an Agent Viewable String such as `outbound_customer_phone`. Define the matching name and type in the receiving treatment flow and verify its E.164 value reaches the representative.
4. **Set the outbound team's widget lookup.** In **Control Hub → Contact Center → Desktop layouts**, edit the layout assigned to the outbound rep team. Set `customer-journey-widget` → `attributes` → `cad-variable-lookup` to `outbound_customer_phone` and retain `properties.interactionData` as `$STORE.agentContact.taskSelected`. Verify the rep is using that team and sees the intended customer's Journey profile. A missing or invalid destination should leave customer history unavailable. [Cisco widget properties](https://github.com/CiscoDevNet/cjaas-widgets/blob/main/CustomerJourney/README_VERSION_10.0.0.md#customer-journey-widget-properties)

`cad-variable-lookup` configures the Desktop widget's lookup. The AI Memory service resolves the identity and saves the insight through its native path. Verify native memory independently by reading the resolved profile and checking the receiving AI agent session. The outbound lab proved the native memory write with the CAD field in place. Removing the field was outside the test.

### Test recall in both directions using the same phone

1. **Record a baseline.** Use one approved test phone as the inbound caller and the outbound campaign destination. Confirm that both test preferences below are new for that customer. Keep both preferences out of uploaded campaign fields and the agent prompt.
2. **Run outbound → inbound.** Answer the campaign call and say, “I want to choose my own repair shop when I compare my options.” Complete the call. Resolve the customer profile using the original dialed number. Wait until a new repair-shop insight is visible and its `sourceInteractionIds` includes the completed outbound call. Then call the inbound number from the same mobile and ask, “Based on our previous conversation, what should we compare first?”
3. **Run inbound → outbound.** Start a fresh inbound call from the same phone and state a second preference, “When comparing options, I want the full annual cost.” Complete the call and verify the new insight and its inbound source interaction on the same profile. Then have the outbound campaign call the same mobile and ask, “Based on what I told you last time, how should we compare the cost?”
4. **Check recall and the rep view.** In AI Agent Studio, verify that the callback received the expected memory in its session evidence and that the agent used the preference before the caller repeated it. If the test includes a handoff, verify the same profile in Customer Journey after the rep accepts. Record each direction separately. A missed call leaves recall pending.

For an authorized profile read, use the regional Journey **Customer Context Resolve** operation, `POST /v1/api/customer-context/resolve?workspaceId={workspaceId}`, with a JSON body such as `{"alias":"+12025550100"}`. Use the organization's Customer Context read authorization and the same workspace for both directions. Match the new insight and its source interaction before placing the callback. The Webex Contact Center MCP Server also documents a read-only customer-context lookup by alias. [Cisco MCP customer-context reference](https://developer.webex.com/mcp/docs/contact-center-mcp-server)

## Validation

| Scenario | Expected evidence |
| --- | --- |
| First call establishes a preference | A new insight appears on the matching customer profile, linked to the first interaction. |
| Same caller returns | The agent session receives the eligible insight and uses it before the caller repeats it. |
| Human handoff | The representative sees the corresponding customer context in Customer Journey. |
| Outbound → inbound recall | An outbound-sourced insight appears on the called customer's profile. A subsequent inbound call from that phone receives and uses it before the caller restates it. |
| Inbound → outbound recall | An inbound-sourced insight appears on the same profile. A subsequent campaign call to that phone receives and uses it before the caller restates it. |
| Outbound handoff receives an invalid or missing customer number | The representative sees no unrelated profile. Check the widget lookup independently of the AI session's memory. |
| Caller corrects a preference | The AI uses the current correction. Check later insight updates separately. |
| Different identity or unavailable memory | The AI continues with ordinary intake and does not disclose the first caller’s preference. |
| Transfer or engine variant | The intended recipient receives the insight, and repeat questions and stale context are checked on that path. |

## Operations and handoff

Record insight creation, AI retrieval, spoken use, and human display as separate checks. Capture the source call ID and profile update time. Start the callback after the new insight is visible on that profile. If the new preference is missing, compare those timestamps and inspect the AI session for incoming memory before changing the prompt.

## Security and privacy

Use approved types of context. Keep sensitive facts and identifiers out of examples and avoid disclosing remembered details before the use case permits it. Apply the organization’s access and retention rules. Treat a saved preference as context for a conversation and verify authorization separately before any transaction.

## Evidence and outcomes

The FDE voice test enabled future-only memory. One call generated a payment preference, and a later representative saw it in Customer Journey. A returning call's AI agent retrieved and recalled the preference without the caller repeating it. A later transcript also showed the agent using the preference in its first reply to a lower-payment request, with intermittent audio reported on that call. Verify audible use in the target environment. The lab also observed a callback beginning before the new insight finished writing. On November 30, the lab resolved the original dialed phone in Journey and found a newly saved repair-shop preference whose source list included the exact outbound campaign interaction. The recall attempt ended with no answer. The two cross-direction spoken recall checks remain acceptance tests for the deployment. [Outbound lab evidence](https://github.com/WebexCC-SA/FDE-Engagement/pull/51#issuecomment-7283312909)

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
