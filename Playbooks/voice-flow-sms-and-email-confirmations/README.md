# Send SMS and email confirmations from Webex Voice Flow

## Summary

Let a voice AI agent offer text or email after a quote, order, or request is saved. Use one Webex Voice Flow fulfillment contract for inbound and outbound campaign calls. Adapt the entry data and the Virtual Agent V2 continuation to the route.

## Owner and maintenance

- Proposed owner: Krishna Tyagi
- Maintaining team: FDE Team
- Revalidate sender assets, channel outcomes, and the selected engine’s action contract when the route or engine changes.

## Applicability

Use this pattern when the caller can authorize a confirmation during a voice conversation and the tenant supports native **Send SMS** and **Send Email**. The Voice Flow performs delivery using the saved transaction and the caller’s approved options. This guide covers notifications for an already verified reference.

## Prerequisites

- Published autonomous AI agent and a Voice Flow using Virtual Agent V2. The inbound and campaign treatment routes may use different AI engines and action types.
- Tenant support for both native send activities, provisioned and approved digital sender assets, and the SMS and email entry point bindings required by the activities.
- Trusted call context and a saved quote, order, or request reference from a flow or authorized backend.
- A test phone and inbox, approved templates, and records for testing consent, decline, and retries.

## Import and test samples

- [Flow Designer channel test export](exports/voice-confirmation-channel-test.json) exercises the native **Send Email** and **Send SMS** activities with separate outcomes and a synthetic transaction reference.
- [Configuration and action mapping example](settings/voice-confirmation-contract.example.json) shows the fixture settings, source-flow inputs, and destination rules for inbound and campaign routes.

1. In Control Hub, go to **Contact Center → Customer Experience → Flows → Manage flows → Import**. Import the export as a new draft in a test tenant. Open **SendConfirmationEmail** and **SendConfirmationSMS** and select your local email and SMS entry points.
2. Keep `fixture_enabled`, `email_approved` and `sms_approved` false for the first no-send test. Validate and publish a test version, bind it to a dedicated test entry point, and verify a fresh call skips both send activities.
3. For a positive test, set `fixture_enabled` and only the requested channel flags to true. Set a controlled inbox or a controlled E.164 handset number. Publish the revised test version and verify the entry point selects it. Import defaults leave recipients blank, so choose those destinations explicitly. Use the same synthetic reference in the fixture and expected messages.
4. Compare the channel activity results with actual receipt. An error or timeout must leave the other channel’s result independently observable. The sample uses fixture variables to test delivery safely and has no AI-agent dependency. For the AI-triggered test, map the approved action fields using the companion JSON in your existing inbound or campaign treatment flow. Test the selected engine’s action return separately.

The export was checked offline. Native validation, sender binding checks, and inbox or handset receipt remain target-tenant checks. Disable the fixture switches after testing.

## Architecture and flow

```mermaid
flowchart LR
    I["Inbound voice route"] --> A["AI collects channel preference and consent"]
    O["Outbound campaign treatment"] --> A
    A --> B["Voice Flow verifies reference, permission and recipient"]
    B -->|"Text approved"| S["Native Send SMS"]
    B -->|"Email approved"| E["Native Send Email"]
    S --> R["Keep a result for each requested channel"]
    E --> R
    R --> C["Resume, queue or finish per route"]
```

## Implementation

1. **Provision senders and map the entry points.** Read back the active SMS sender and email sender configuration. In Flow Designer, add one native Send SMS activity and one native Send Email activity. Verify the selected sender bindings and include success, error, and timeout handling where exposed.
2. **Separate transaction creation from optional delivery.** Save and verify the reference first. Let the AI agent offer text, email, both, or neither. For email, read back the complete address and confirm it naturally. Carry the confirmed address and each channel’s approval into the delivery action. If the caller corrects the address, use the corrected and confirmed address.
3. **Bind the action to the engine.** For the verified inbound event-and-resume pattern, use a separate source-flow event for delivery and read only declared fields. On the campaign’s Speech-to-Speech route, use a validated exit or handoff contract to supply permission and the saved reference to the Voice Flow. Verify same-session return only for engines and action paths that support it. The authorization and send rules are shared.
4. **Verify the reference and resolve the recipient in Voice Flow.** Compare the action’s reference with trusted saved context. Resolve SMS to the approved inbound customer identity or the original campaign called customer number. Check the binding against the live call records. Normalize the phone number to the required format and validate the explicitly confirmed email address. Use a deterministic authorization gate for each channel and build structured JSON from declared fields where a payload is required.
5. **Send only on approved channels.** Preserve the result for each requested channel. Prevent duplicate sends using the transaction reference, channel, and normalized recipient within the supported persistence scope. On an uncertain timeout, check delivery state before retrying. If retries span calls, use a durable deduplication or idempotency mechanism.
6. **Continue with the outcome.** For a resumable action, return the channel results to the existing AI session. For a terminal or rep route, follow the configured exit using the same reference and outcome fields. Describe gateway acceptance as submitted and confirm receipt only when supported by delivery evidence.

A proposed mapping needs only the saved reference, separate SMS and email approvals, and the confirmed email address when applicable. Resolve trusted contact identifiers and the SMS destination in Voice Flow. Add the real activity output names and outcome values from the selected tenant before deploying.

When an HTTP handoff requires JSON, extract the declared fields and serialize them explicitly. Raw Virtual Agent V2 metadata can render as a Java-style `key=value` map. In the inbound event-and-resume example, carry the result as serialized JSON in a String and verify the actual event name and payload received by the existing AI session.

## Validation

| Scenario | Expected evidence |
| --- | --- |
| Inbound SMS and email | Both messages arrive at the approved destinations and contain the same saved reference. |
| Outbound SMS and email | Both messages arrive. The text reaches the called customer number. Verify the route’s configured continuation or handoff. |
| One channel or decline | Only the approved channel runs. Neither runs after a decline. |
| Corrected email | One send reaches the confirmed corrected address. |
| Repeat request or timeout | The flow either safely deduplicates or confirms delivery state before any retry. |
| One channel fails | Preserve and communicate each channel’s result independently. |
| Mismatched reference or ambiguous permission | The gate blocks the send and follows the clarification or failure path. |

## Operations and handoff

For each test, collect the inbound or campaign call record, saved reference, gate result, native activity outcome, and handset or inbox evidence. If the call goes to a rep, compare the same reference and delivery state in Agent Desktop.

## Security and privacy

Validate recipient identity and consent for each send. Use approved message content and include only the information needed. Keep credentials in the provisioned sender or authorized connector and use synthetic contact details in shared materials.

## Evidence and outcomes

One inbound call verified a saved reference, one email submission, one SMS submission, and a subsequent rep connection. Independent inbox and handset receipt of both channels on that same call remains an acceptance check. A separate campaign call verified SMS on the handset. Outbound dual-channel receipt remains an acceptance check before claiming parity.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Text goes to the wrong number | Trace the route’s resolved SMS destination and compare it with the intended customer identity and the campaign contact record. |
| Native success branch fires but nothing arrives | Inspect the native result, sender registration and channel status. Verify on the handset or inbox. |
| Agent repeats the opening after sending | Check whether the route is using a supported return event to the existing session, and whether the event data was mapped correctly. |
| A duplicate notification arrives | Check where the transaction, channel, and recipient key is stored and how the flow handles retries and uncertain outcomes. |

## References

- [Build and manage flows with Flow Designer](https://help.webex.com/article/nhovcy4)
- [Configure Custom Data and Custom Events for AI Agents](https://github.com/WebexCC-SA/FDE-Playbook-Catalog/tree/main/Playbooks/configure-custom-data-custom-events-ai-agents)
- [Google Maps MCP and SMS Fulfillment](https://github.com/WebexCC-SA/FDE-Playbook-Catalog/tree/main/Playbooks/google-maps-mcp-autonomous-voice-sms)
- [Visual Appointment Confirmation](https://github.com/ciscoAISCG/webex-cx-ai/tree/main/Playbooks/visual-appointment-confirmation)
