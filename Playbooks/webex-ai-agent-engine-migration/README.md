# Webex AI Agent Engine Migration Playbook

## Summary

Migrate an existing autonomous voice agent from Webex AI Pro 1.0 or
Webex AI Pro-US 1.0 to the corresponding 2.0 engine. Keep the original
agent as a baseline while you test a separate candidate and compare
both versions under controlled voice traffic.

## Owner and maintenance

- Owner: gasathiy
- Maintaining team: Webex CC FDE
- Reviewer: FDE Team Lead
- Last validated: November 30, 2026

## Applicability

Use this playbook for an existing Webex Contact Center autonomous voice
agent.

## Prerequisites

You need access to AI Agent Studio and Flow Designer, permission
to manage the agent and flow, a controlled voice entry point, agreed
acceptance criteria, and a known rollback version. This playbook does
not cover creating a new 1.0 agent or migrating digital channels.

## Architecture and flow

In the baseline flow, all test calls go to the existing 1.0 agent.
In the comparison flow, PercentAllocation distributes calls between
the original 1.0 agent and the 2.0 candidate. Use the approved allocation
for your test window.

## Implementation

Follow the [illustrated migration procedure](artifacts/webex-ai-agent-migration-playbook-no-footer-mark.docx)
for the original steps and screenshots. It covers inventorying the
baseline, importing a separate candidate, choosing the corresponding
2.0 engine, using Optimize instructions, testing both versions, and
configuring the voice traffic split. It also explains how to update
downstream references when the new Virtual Agent activity uses
different output variable names.

## Validation

Run the same representative scenarios against both versions. Verify
that each flow branch reaches the intended agent and that downstream
actions, transfers, and error paths still work. Compare the results
against the agreed acceptance criteria before increasing traffic to 2.0.

## Rollback

If the candidate regresses, restore the previous flow version or route
traffic back to the 1.0 branch while it is still available.

## Operations and handoff

Record the agent and flow versions, the approved traffic allocation,
test results, and the rollback owner. Monitor action failures,
escalations, transfer completion, and response times during the test.

## Security and privacy

Use synthetic data in test calls. Restrict access to exported agent
configurations and do not include credentials, customer data, or
tenant identifiers in shared artifacts.

## Evidence and outcomes

The playbook author confirmed that the migration met the agreed
acceptance criteria on November 30, 2026. The screenshot showing
4 of 10 scenarios passed illustrates an evaluation run; it is not
the acceptance result. No separate test record is included.

## Troubleshooting

If downstream activities fail only on the 2.0 branch, check whether
they still reference outputs from the original Virtual Agent activity.
If the observed split differs from the configured allocation, verify
the published flow and entry-point binding before drawing conclusions
from a small call sample.

## References

- [Webex AI Agent Studio Administration Guide](https://help.webex.com/en-us/article/ncs9r37)
- [What's new for administrators in Webex Contact Center](https://help.webex.com/en-us/article/nv7abhz)
