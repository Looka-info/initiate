# Initiate MCP

Request a private store from your AI assistant. Review the proposed store in Initiate before anything is created.

[Store brief](templates/store-brief.md) · [Connection settings](templates/connection.example.json) · [Tool arguments](templates/create-store.json)

## What is MCP?

[Model Context Protocol](https://modelcontextprotocol.io/) is an open standard that lets an AI client discover and use tools provided by another application. Initiate provides one tool, `initiate_create_store`. The assistant collects the details. You choose the organization and approve the store in your browser.

This repository contains setup instructions and reusable templates. You need access to a running Initiate instance and an organization you own. Cloning the templates does not start a server.

## Connect your client

1. Sign in to Initiate in the browser you will use to review requests.
2. Open your instance’s **Developers → MCP** page and copy its endpoint. Use an MCP client that supports pre-registered public OAuth clients, PKCE S256 and resource indicators.
3. In the client, enter the settings below. The [connection template](templates/connection.example.json) is a reference for filling in client settings. Import formats vary by client.
4. Check the client origin in the consent screen, select one organization and choose **Allow store requests**.

| Setting | Value |
| --- | --- |
| Transport | Streamable HTTP |
| Server URL and OAuth resource | `https://initiate.example/mcp` — replace with your instance’s endpoint |
| Client ID | `initiate-stores` |
| Client secret | None |
| Authorization | OAuth authorization code with PKCE S256 |
| Scope | `stores:create` |
| Callback | The exact URL registered with your Initiate operator |

For an instance on your own computer, the default endpoint is `http://127.0.0.1:3000/mcp` and the default local callback is `http://localhost:6274/oauth/callback`. A hosted AI client needs a reachable HTTPS endpoint. This repository does not provide a hosted endpoint.

## Request a store

Copy the [store brief](templates/store-brief.md) into your assistant, or try this example.

> Request a private store called North Studio. Use PKR and the Forest brand. Show me the Initiate review link, then wait for my decision.

For a manual tool call, select `initiate_create_store` and use the [JSON arguments](templates/create-store.json). Generate a fresh UUID for each new request. Keep the same UUID and identical details when checking its status.

| Field | Accepted values |
| --- | --- |
| `name` | Store name, 1–80 characters |
| `currency` | PKR, EGP, USD, EUR, GBP, AED |
| `brand` | Forest, Clay, Indigo, Ink |
| `idempotencyKey` | A unique UUID for this request |

If your client supports MCP resources, read `initiate://stores/options` for current choices. The `setup-store` prompt can guide the conversation.

## Review the result

Open the returned `reviewUrl` in the same signed-in browser. Check the organization, name, currency and brand. Select **Create private store** or **Decline request**. Repeat the original tool call to read the result.

| Status | Meaning |
| --- | --- |
| `pending` | Waiting for the owner’s decision |
| `creating` | Initiate is processing the approved request |
| `created` | The private store exists and the response includes `storeId` |
| `declined` | The owner declined the request |
| `failed` | Check the dashboard before trying again |

A connection lasts up to ten minutes. Revoke it under **Dashboard → MCP requests** or sign out. If the connection expires or the server restarts, check your dashboard before reconnecting.

The tool cannot publish a store, modify a catalog or take payments. Never paste passwords, API keys, access tokens or browser cookies into an assistant or these templates.
