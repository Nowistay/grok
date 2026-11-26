# Nowistay for Grok

[Website](https://www.nowistay.com) · [Setup guide](https://www.nowistay.com/help/how-to-connect-chatgpt-claude-to-nowistay-mcp) · [Pricing](https://www.nowistay.com/pricing)

Run your vacation rental business from Grok. This plugin connects Grok Build to your [Nowistay](https://www.nowistay.com) account so you can check bookings, availability and prices, read and answer guest messages, check your review score and reply to guest reviews, plan cleaning and maintenance missions, edit welcome guides, and maintain the private knowledge your AI co-host uses, without switching tools.

## Install

In Grok Build, open `/plugin`, search for **Nowistay**, and install.

On first connection, Grok opens the Nowistay sign-in page in your browser. Sign in with your Nowistay account and approve the requested access. No API key is needed and nothing should be pasted into chat.

On grok.com, you can also add Nowistay as a custom connector: open [grok.com/connectors](https://grok.com/connectors), click **New Connector**, choose **Custom**, enter `https://api.nowistay.com/mcp` and sign in.

## What you can ask

- "What needs my attention today across my properties?"
- "Raise the nightly rate by 10% on Fridays and Saturdays in July for The Beauty Villa."
- "Show me the last messages from the guest arriving tomorrow and draft a reply."
- "What is my review score on the studio, and which reviews still need an answer?"
- "Create a direct booking for 12 to 15 August and send a payment link."
- "Who is assigned to next week's cleanings?"
- "Update the Wi-Fi password in the welcome guide."
- "Build a CSV of last month's revenue and cleaning costs by property."

## What you get

- **MCP server** `nowistay` at `https://api.nowistay.com/mcp` (Streamable HTTP, OAuth 2.1).
- **Skills** that tell Grok how to use the Nowistay tools well:

| Skill | What it does |
| --- | --- |
| `daily-brief` | Arrivals, departures, urgent missions and guest conversations that need a decision |
| `calendar-revenue` | Review and update availability, nightly rates, stay rules and restrictions |
| `direct-bookings` | Create or update direct bookings, with optional payment links |
| `guest-messaging` | Find conversations, summarize them, draft and send replies |
| `guest-reviews` | Review score, recent guest reviews, public replies and listing links |
| `guest-records` | Find returning guests and add guests to your customer base |
| `team-operations` | Plan, assign and follow up cleaning, maintenance and custom missions |
| `welcome-guide` | Create and edit welcome guide pages, translations and images |
| `property-knowledge` | Maintain and copy the private Q&A your AI co-host answers from |
| `portfolio-reporting` | Revenue, fees, commissions, cleaning costs and workload reports across properties |

## Requirements

- A Nowistay account. Sign up at [nowistay.com](https://www.nowistay.com).
- Properties with the AI co-host feature and an active Nowistay PMS connection. Other properties are not visible to the assistant.

## How changes are applied

Every change goes through two steps. The assistant first stages the change with a preview tool and shows you exactly what will happen. Nothing is written until you confirm and the assistant calls the matching confirm tool with the one-time approval token from that preview. Read-only questions never change your data. Every tool carries MCP annotations (`readOnlyHint`, `destructiveHint`, `idempotentHint`, `openWorldHint`).

## Authentication and network

The plugin contains only instructions (skills) and a reference to the Nowistay MCP server. It runs no local code, has no hooks, and stores nothing on your machine apart from the sign-in token Grok keeps.

Authentication is OAuth 2.1 authorization code with PKCE and dynamic client registration; Grok handles the flow. Network endpoints:

- `https://api.nowistay.com/mcp`: hosted MCP server (Streamable HTTP)
- `https://api.nowistay.com/oauth/authorize`, `/oauth/token`, `/oauth/register`: OAuth 2.1 + dynamic client registration
- `https://api.nowistay.com/.well-known/oauth-authorization-server`, `/.well-known/oauth-protected-resource`: discovery metadata
- `https://app.nowistay.com`: sign-in and consent screen during authorization

Credentials: a Nowistay account. The token is scoped to that account and sent as `Authorization: Bearer` on `/mcp`.

## Data

The server returns property, calendar, booking, mission, guest, message, review, welcome guide and knowledge base data for your eligible properties only. Guest contact details and private notes are omitted by default and returned only when you explicitly ask for them. Nowistay does not send your data to any other destination through this plugin.

See the [Nowistay privacy policy](https://www.nowistay.com/privacy) and [terms of use](https://www.nowistay.com/terms-of-use).

## Support

Contact us at [nowistay.com/contact-us](https://www.nowistay.com/contact-us).
