<a href="https://cargoscope.io/ai-apps"><img alt="CargoScope" src="assets/cargoscope.png" width="72" height="72"></a>

# Connect to the CargoScope MCP server

CargoScope is a proprietary hosted service. This public guide contains setup instructions, demo images and registry files. The server source code stays private.

**Which containers need a trucker before their last free day?**

Ask in ChatGPT, Claude or Gemini. [CargoScope](https://cargoscope.io/) looks up the containers in your freight team’s workspace. You can see which ones have arrived, who’s handling pickup and where your team still needs to enter a deadline.

[Connect ChatGPT](https://cargoscope.io/ai-apps#connect-chatgpt) · [Connect Claude](https://cargoscope.io/ai-apps#connect-claude) · [Connect Gemini](https://cargoscope.io/ai-apps#connect-gemini)

## Connect your workspace

Copy this address into the custom connector settings of a supported app.

```text
https://mcp.cargoscope.io/mcp
```

Sign in to CargoScope and approve the connection. Start a new chat and ask **“What needs attention today?”** Your assistant can look up shipments, bookings and bills of lading using your existing workspace permissions.

CargoScope hosts the server. You don’t need a local install or an API key. Sign-in is limited to **ChatGPT, Claude and Gemini**. Check the [setup guide](https://cargoscope.io/ai-apps) for account, plan and region requirements.

Explore other MCP servers on [ToolIndex](https://toolindex.org/).

## From the morning check to pickup

### Flag the shipments that need a call

> Which containers are at risk of demurrage? Put the earliest last free day first. Show missing dates separately.

CargoScope flags [demurrage risk](https://cargoscope.io/demurrage-detention-alerts). Last free days come from your team. Confirm the deadline with the terminal before dispatching a truck.

<img src="assets/at-risk.webp" width="620" alt="CargoScope demo workspace showing three shipments at risk, including containers in Miami and Seattle">

### Give a customer a precise update

> Find booking 680412953. What was the last confirmed move, and when is the vessel expected in Rio Grande?

In the demo below, the vessel left Charleston on October 11. October 25 is the shipping line’s estimate for Rio Grande. The container has yet to arrive.

![CargoScope demo booking showing the confirmed departure from Charleston and the estimated arrival in Rio Grande](assets/booking.webp)

*Both screenshots show the CargoScope demo workspace. In your chat, use a reference from your own workspace.*

### Plan the handoff

> Which containers have been discharged but still need a trucker? Group them by port.

Ask for the [containers on a bill of lading](https://cargoscope.io/bill-of-lading-tracking) or check a single [booking](https://cargoscope.io/booking-tracking). Owners and admins can assign an existing trucker and record a last free day. Assigning a trucker updates your workspace. It doesn’t book a pickup with the terminal.

## Access, credits and privacy

- **Access** follows your role. Your workspace can restrict who connects. Sharing, restoring and completing shipments require a separate confirmation.
- **Tracking** is included with every CargoScope plan and trial. Each new shipment you start tracking uses a tracking credit. Check [plan limits](https://cargoscope.io/pricing) before adding a batch.
- **Data** requested by the assistant goes to its provider. Use an app your company approves. The connector cannot change billing, passwords or team membership, or permanently delete records.
- **Disconnect** from **Settings → Integrations** in CargoScope at any time.

## Server details

| | |
| --- | --- |
| Transport | Streamable HTTP |
| Sign-in | OAuth with PKCE |
| Registry manifest | [server.json](server.json) |
| Publisher | [CargoScope LLC](https://cargoscope.io/) |

[Support](https://cargoscope.io/support) · [Privacy](https://cargoscope.io/privacy) · [Terms](https://cargoscope.io/terms)

© CargoScope LLC. All rights reserved.
