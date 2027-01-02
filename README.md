# Halo MCP server

Send money in Korea by asking Claude, ChatGPT or any MCP client. Your AI agent finds the recipient and creates the send request, or asks friends to pay you back for a shared bill; you approve every request with your passkey in the Halo app.

- Endpoint: `https://mcp.tryhalo.now/`
- MCP Registry name: `now.tryhalo/halo`
- Docs: [English reference](https://tryhalo.now/docs/mcp/en) · [한국어 안내](https://tryhalo.now/docs/mcp)
- Website: [tryhalo.now](https://tryhalo.now)

This repository holds the public documentation for the hosted server. The server itself runs at the endpoint above; there is nothing to install.

## What you can ask

> "What's my Halo balance?"
> "Send 24,000 won to Minji for dinner."
> "Split 90,000 won between Seoyeon, Junho and Minjun."
> "Did the money to Seoyeon go through?"
> "Ask Seoyeon, Junho and Minjun to settle last night's 120,000 won dinner, me included."

> "Halo 잔액 얼마야?"
> "민지한테 저녁값 24,000원 보내줘."
> "90,000원을 서연, 준호, 민준이랑 나눠서 보내줘."
> "어제 회식 12만원 4명 1/n 정산해줘."

## How a send works

1. You ask your agent to send money.
2. The agent finds the recipient in your Halo contacts and calls `request_send` (or `request_send_batch` for a group).
3. The request waits in the Halo app. Nothing moves until you approve it with your passkey. You can reject it, and it expires after 24 hours.
4. Once approved, the money goes to the recipient's bank account or Halo balance. Someone without a known account gets a claim link by text message.

The agent never sees your passkey, and phone and account numbers reach it only masked.

## How a settle request works

1. You ask your agent to get money back, for example to split a bill.
2. The agent calls `ask_to_settle` once with everyone, giving the total (split evenly) or each person's amount. With a total, you are counted in unless you say otherwise, and the approval screen shows your own share.
3. You approve the whole list once in the Halo app with your passkey. Nothing leaves your balance.
4. Each person is asked to pay their share. People the Halo app can notify get a notification and pay from their Halo balance; people without the app, or with its notifications off, get one text message with your bank account. Automatic reminders go on day 3 and day 7 unless you ask otherwise, only to people the app can notify. The agent can stop asking with `cancel_request`.

## How a recurring or scheduled send works

1. You ask your agent to send a fixed amount later: once on a date, or daily, weekly or monthly.
2. The agent calls `request_scheduled_send`. Nothing is set up until you approve it once in the Halo app with your passkey; the request expires after 24 hours.
3. From then on, each run sends exactly that amount to that recipient with no further approval.
4. You can ask the agent to stop it for good with `stop_scheduled_send`. A new amount or recipient needs a new request and a new approval.

## Connect

You need a Halo account (Korea residents, 19 or older), made in the Halo app.

**Claude**: Settings > Connectors > Add custom connector, paste `https://mcp.tryhalo.now/`, then tap Connect (연결하기) on Halo's page and confirm with your passkey. On a computer without your passkey, scan the QR code on that page with your phone. Halo is also listed in the [Claude connector directory](https://claude.ai/directory/connectors/halo).

**Claude Code**:

```bash
claude mcp add --transport http halo https://mcp.tryhalo.now/
```

**ChatGPT**: connect Halo from its page in [ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6b1bb0baff108191a663bd8be063c730), then tap Connect (연결하기) on Halo's page and confirm with your passkey, or scan the QR code there, as with Claude.

**Other MCP clients**: add a remote MCP server (custom connector) with the URL `https://mcp.tryhalo.now/` and approve the connection on Halo's page when it opens.

## Protocol

- Transport: Streamable HTTP, stateless, JSON responses
- Protocol versions: 2025-11-25, 2025-06-18, 2025-03-26, 2024-11-05
- Auth: OAuth 2.1 with PKCE (S256); Dynamic Client Registration (public clients, no secret) or a client metadata document URL as the `client_id` (with a `jwks_uri`, signed in with `private_key_jwt`); rotating refresh tokens
- Authorization server: `https://tryhalo.now`
- Signing in never creates a Halo account; you revoke an agent in the Halo app and access stops at once

## Scopes

| Scope | Allows |
|---|---|
| `halo.read` | See the balance, recent activity, the status of requests, and recurring and scheduled sends |
| `halo.send_request` | Find and list contacts; ask to save or change a contact, and create send requests (to one person or many at once), settle requests, and recurring or scheduled sends, each approved in the app with your passkey; cancel requests and stop recurring or scheduled sends |

An agent can't change its own scopes. `tools/list` returns only the tools the token's scopes allow.

## Tools

| Tool | What it does | Class | Scope |
|---|---|---|---|
| `get_balance` | Shows how much you can send now | Read | `halo.read` |
| `list_activity` | Recent money sent and received, and where each send is | Read | `halo.read` |
| `get_send_request` | Status of a request this agent made: a send, settle request, recurring or scheduled send, or contact | Read | `halo.read` |
| `list_scheduled_sends` | Your recurring and scheduled sends, with the next run and recent runs | Read | `halo.read` |
| `find_contact` | Finds a contact by name or nickname | Read | `halo.send_request` |
| `choose_send_method` | Asks whether to send to a new recipient by number or by account | Read | `halo.send_request` |
| `list_contacts` | Lists your contacts | Read | `halo.send_request` |
| `get_permissions` | Shows what this agent may do | Read | none |
| `list_my_actions` | Sends, settle requests, and recurring or scheduled sends this agent asked for, and where each stands | Read | none |
| `add_contact` | Asks to save a person to your contacts; saved once you approve it in the app with your passkey | Write | `halo.send_request` |
| `update_contact` | Asks to change a contact's number or account; changed once you approve it in the app with your passkey | Write | `halo.send_request` |
| `submit_feedback` | Sends feedback to the Halo team | Write | none |
| `request_send` | Creates a send request to one person, approved in the app with your passkey | Sensitive write | `halo.send_request` |
| `ask_to_settle` | Asks one or more people to pay you, approved once in the app with your passkey | Write | `halo.send_request` |
| `cancel_request` | Cancels a request this agent made that is still waiting for approval (send, settle, recurring or scheduled send, or contact), or stops asking those who haven't paid an approved settle request | Write | `halo.send_request` |
| `request_send_batch` | Creates one send request for 2 to 100 people, approved together | Sensitive write | `halo.send_request` |
| `request_scheduled_send` | Requests a recurring or scheduled send of a fixed amount, approved once in the app with your passkey | Sensitive write | `halo.send_request` |
| `stop_scheduled_send` | Stops a recurring or scheduled send for good | Write | `halo.send_request` |

Inputs, outputs, statuses, errors and limits are in the [English reference](https://tryhalo.now/docs/mcp/en).

## Limits

- At most 10 send requests waiting for approval per user, and at most 10 recurring or scheduled sends waiting for approval
- A batch has 2 to 100 recipients
- A request expires 24 hours after it is made
- Every send counts toward your own Halo account limits, whichever agent made it

## Support

support@tryhalo.now · [Privacy](https://tryhalo.now/legal/privacy) · [Terms](https://tryhalo.now/legal/terms)

Halo is operated by Halo Inc. (주식회사 헤일로), Seoul. Halo is not a bank; a Halo balance is a prepaid payment instrument, not a bank deposit.

[![M8ven Score](https://m8ven.ai/badge/mcp/tryhalo-halo-mcp-a9stg4?v=b3b4263259513a2c536cac3a63161878)](https://m8ven.ai/mcp/tryhalo-halo-mcp-a9stg4?s=readme)
