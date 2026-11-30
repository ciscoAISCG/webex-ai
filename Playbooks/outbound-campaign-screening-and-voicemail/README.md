# Handle call screening and voicemail in Webex outbound campaigns

## Summary

Use Campaign Manager and Flow Designer to play a callback message on detected voicemail and keep the live-answer route available to a voice AI agent. Validate call screening on the receiving phone and correlate it with the Webex call result.

## Owner and maintenance

- Proposed owner: Krishna Tyagi
- Maintaining team: FDE Team
- Review the dialer result mapping and handset tests when the dialer, AI engine, carrier, or mobile OS changes.

## Applicability

Use this pattern for a Webex outbound IVR campaign with an approved callback use case, an autonomous voice AI agent, and optional human handoff. The lab verified detected voicemail and observed iPhone screening on a call classified as live voice. Screened calls and human pickup can reach the same voice path.

## Prerequisites

- Campaign Manager access, an isolated test campaign, an eligible Outdial ANI, an outdial entry point, and authorized test contacts.
- Flow Designer access, a published campaign result flow, a treatment entry point and voice flow, and a published AI agent. Map the rep queue if the agent can escalate.
- A test phone on which you can control call screening, answer calls normally, and replay saved voicemail. Keep the test ANI unsaved for the unknown-caller case.
- On the test iPhone, verify **Settings → Apps → Phone → Screen Unknown Callers → Ask Reason for Calling** before the screened attempt. Record whether the handset actually displays the screening banner.
- An approved callback number, message, contact list, and applicable outreach and recording settings.

## Import and test samples

- [Flow Designer export](exports/campaign-result-voicemail.json) contains the campaign-result flow, including the CPA case, AMD voicemail branch, and live-answer GoTo.
- [Campaign configuration example](settings/campaign-screening.example.json) records the test dialer settings, required bindings, and expected results. Use it as a setup reference in Campaign Manager.

1. In Control Hub, go to **Contact Center → Customer Experience → Flows → Manage flows → Import**. Import the export as a new draft in a test tenant. Review the **Outbound Campaign Call Result** event in Flow Designer.
2. Open **GoToTreatment** and select a local voice treatment entry point. Its voice flow should already route to the test AI agent. Recheck the **PlayVoicemail** TTS connector and replace the fictional callback number with your approved test callback number.
3. Validate and publish a test version of the campaign result flow. Bind the outbound entry point to that version. In Campaign Manager, select the entry point and a test Outdial ANI. Keep the calling list limited to an approved test handset.
4. Run the validation cases below. Verify the actual phone result and the Webex branch on the same attempt. The exported sample was checked offline. Native validation and handset verification are required in the target tenant.

## Architecture and flow

```mermaid
flowchart LR
    A["Campaign"] --> B["Outdial entry point"]
    B --> C["Campaign result flow"]
    C -->|"AMD"| D["Play callback message"]
    D --> E["Disconnect"]
    C -->|"Live voice"| F["GoTo Entry Point"]
    F --> G["Voice treatment and AI agent"]
    G --> H["Rep queue when requested"]
```

## Implementation

1. **Map the campaign.** In Campaign Manager, map the outbound campaign to its outdial entry point and verify the published flow version selected by that entry point. Check the eligible Outdial ANI and campaign calling window. Use isolated test resources for the initial deployment.
2. **Set the dialer baseline.** Under **Dialer configuration**, read back Call Progress Analysis (CPA), Answering Machine Detection (AMD), and terminating tone detection. For this pattern, enable all three. Record the analysis settings and keep them fixed during the initial comparison. Tune one setting at a time if the results show an issue.
3. **Handle detected voicemail in the campaign result flow.** Under **Event flows → OutboundCampaignCallResult**, keep the live-voice result mapped to the treatment entry point. Route AMD to **Play Message**, then **Disconnect Contact** on completion and on the supported error path. Check the rest of the outcome mappings and keep busy, no-answer, and error handling explicit. Publish and read back the selected flow version.
4. **Prepare the message.** State the business name, a general reason for calling, and the callback number. Use a short recording or text-to-speech message. Replay the saved voicemail to confirm that the opening and every digit survive tone detection and playback.
5. **Handle screening on the live path.** Verify what the selected engine can observe before its first utterance. If there is a reliable screening signal, give only the business name and general purpose, wait for the human, and then personalize after the appropriate identity check. If the opening can reach screening without a reliable signal, use a privacy-safe opening and move personalization to the confirmed conversation. Preserve the intended direct-pickup experience in the regression test.
6. **Verify the GoTo boundary.** Keep the virtual agent, fulfillment, and rep queue in the treatment flow if they can run there. Match variable names and types across **GoTo Entry Point**, and verify the exact treatment version it resolves to. Keep both flows free of JSON-typed flow variables. When structured context is needed, serialize the declared fields into a String and verify the receiving flow reads it. On a fresh live-answer test, confirm that the treatment starts before checking the greeting.

Example opening for an automated prompt. “This is the Acme service team calling about a request made on our website.” Example voicemail. “This is the Acme service team following up on a recent request. Please call our service line when convenient. Thank you.” Add the approved callback number before deployment.

## Validation

Run each scenario as its own authorized attempt. Record the campaign outcome, selected flow branch, handset disposition, and what the recipient actually heard or saw.

| Scenario | Expected evidence |
| --- | --- |
| Direct pickup | The live branch reaches the treatment and AI agent. Verify the first audible greeting, intended personalization after any required identity check, and handoff if requested. |
| iPhone screens, then the person answers | Capture the banner and response, correlate with the dialer result, then confirm the AI continues with the person. The screening response contains only the business name and general reason. |
| Detected voicemail | The campaign reports AMD, playback completes, the phone saves the full message including the callback number, and the call ends. |
| Screening followed by voicemail | Capture the handset sequence and actual Webex route. Verify that any saved message follows the approved privacy and callback rules. |
| Busy, no answer, or playback error | Each result follows the configured campaign outcome and retry policy. |

## Operations and handoff

For answer-to-audio investigation, capture phone pickup, dialer result, treatment entry, Virtual Agent V2 start, and first audible speech where timestamps are available. Record the source of each time. If screening cannot be reproduced, retain the dialer result and test handset state for comparison with another authorized run.

## Security and privacy

Keep names, account details, quotes, and other personal context out of voicemail and automated screening. Use synthetic contacts and approved callback numbers in shared examples. Apply local outreach, consent, and recording requirements.

## Evidence and outcomes

A test campaign played a complete message after AMD. Three voicemail recordings were saved and the handset transcript confirmed the full callback number in one recording. An earlier screened attempt reached the AI agent on the live path. A subsequent call with screening enabled and the number unsaved went directly to voicemail. The tested Speech-to-Speech 1.0 configuration had no listen-before-welcome control in Studio. A clean screened pickup and the privacy-safe screening opening remain acceptance tests for that route.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| The phone goes straight to voicemail | Compare handset settings and carrier filtering with the campaign result. AMD confirms the branch Webex took. Record the handset or carrier evidence needed to establish why screening did not appear. |
| The voicemail is clipped | Check terminating tone detection, playback timing, and the saved recording. |
| A screen prompt hears the personalized greeting | Check what the agent says before any customer turn and whether the engine exposes a usable screening signal. |
| An answered call is silent | Find the first missing timestamp in the answer-to-audio sequence. Compare a direct-pickup baseline before tuning CPA. |

## References

- [Webex Campaign Manager dialer configuration](https://docs-campaign-for-contact-centers.webexcampaign.com/docs/dialer-configuration)
- [Build and manage flows with Flow Designer](https://help.webex.com/article/nhovcy4)
- [Apple call screening and filtering settings](https://support.apple.com/en-ca/111106)
