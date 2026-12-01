# CX Journey Viewer

The [Webex Journey Viewer](https://go2.cisco.com/cxjourneyviewer) presents journey transactions in a visual timeline. The transaction detail view brings together journey status and identifiers, customer and channel details, an ordered lifecycle of events, and the related conversation. Use it to make a journey easier to review and discuss, whether the underlying flow was built in Webex Connect, another flow builder, or generated with AI.

## What the screen shows

- **Journeys:** Search historic transactions by journey or transaction ID and select a result.
- **Transaction detail:** Review the customer, journey name, channel, transaction/journey ID, and resolution status.
- **Lifecycle:** Follow events and actions in the order they occurred.
- **Conversation:** Read the messages and actions associated with the journey. The screen indicates that live updates refresh periodically.

The example screen shows a resolved SIM swap fraud check associated with a card purchase. Use the transaction shown in the viewer as an example only; avoid sharing real customer information in screenshots or training material.

## When to use it

Use the viewer when you want to walk through a journey with colleagues, explain how steps connect, or review a draft before implementation. It is a visualization aid; it does not replace the source flow builder or validate that a journey will run correctly.

## A simple workflow

1. Open the [Webex Journey Viewer](https://go2.cisco.com/cxjourneyviewer). The direct application URL is [d2xmngzs9k91q0.cloudfront.net](https://d2xmngzs9k91q0.cloudfront.net/).
2. Enter a historic transaction or journey ID in the Journeys search and select a result.
3. Start with the journey status and customer/channel details, then follow the Lifecycle events in order.
4. Read the Conversation alongside the lifecycle to understand the messages and actions behind each step.
5. Compare the observed transaction with the intended flow. Make design changes in the original authoring tool.

The viewer shown here is focused on finding and inspecting historic transactions. Availability of journeys depends on the data connected to the viewer.

## Review tips

- Start with the goal of the journey and the entry point, then follow each path to an outcome.
- Check alternate branches, error paths, and human handoffs, not only the happy path.
- Keep labels and steps understandable to the people reviewing the journey.
- Treat the source flow or design as authoritative if anything in the visualization is unclear.

## Links

- [Open CX Journey Viewer](https://go2.cisco.com/cxjourneyviewer)
- [Open the application directly](https://d2xmngzs9k91q0.cloudfront.net/)

## Access and API keys

For API keys or access to the viewer, contact [davidvee@cisco.com](mailto:davidvee@cisco.com).
