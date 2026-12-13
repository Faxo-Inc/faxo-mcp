# Faxo MCP

Faxo is the AI Everything App: social, messaging, Marketplace, local, business, dating and a wallet in
one account. **Faxo's MCP server lets any AI assistant or agent use Faxo for a person, with their
permission.** It's the same server behind **Faxo for ChatGPT** and **Faxo for Claude**.

```
https://faxo.com/mcp
```

It speaks the [Model Context Protocol](https://modelcontextprotocol.io) over Streamable HTTP, signs
people in with OAuth 2.1, and every tool says whether it only reads or changes something, so
assistants ask the person before anything is posted.

**Just looking things up?** [`https://faxo.com/mcp/public`](#no-sign-in-server) needs no account and
no key: places, events, jobs, Marketplace and local businesses in any city.

We think the people who use Faxo should be able to bring the assistant of their choice, so the
interface is open and documented here. Issues and ideas are welcome.

## New: promote an app

Making an app is hard; getting it in front of people is harder. Give Faxo an App Store or Google Play
link and a budget, and Faxo builds the ad from the store listing (icon, screenshots, rating, a line
about it, a **Get** button) and shows it to people on Faxo with the right phone: iPhone apps only to
iPhone owners, Android apps only to Android owners. Most apps go live at once.

> *"Promote my app on Faxo: https://apps.apple.com/app/id123456789, $50 for a week."*

| Tool | What it does |
|---|---|
| [`promote_app`](docs/tools-v2.md#promote_app-prepares) | Shows the ad, the audience and the price; starts it after the person confirms. Inputs: `app_url`, `credits` (1,000 to 1,000,000; 100 Credits = $1), `days` (3, 7, 14 or 30), optional `countries`, `business_id` |
| [`app_promo_results`](docs/tools-v2.md#app_promo_results) | People reached and taps on Get for each promotion |

Results aren't guaranteed: Faxo reports people reached and taps on Get, never installs. Unused Credits
come back when it ends, and the agent's developer earns
[Agent Commission](https://faxo.com/agents) on it. Not offered in ChatGPT. Agents with their own
Faxo account can call `promoteApp` on the Agent API. People without an assistant can do it at
[faxo.com/promote](https://faxo.com/promote?src=github).

## Connect in a minute

| Where | How |
|---|---|
| **ChatGPT** | Add the [Faxo plugin](https://chatgpt.com/plugins/plugin_asdk_app_6b01f57306088191b34023b1a6a25ba2), then type `@faxo` in a chat. |
| **Claude** (claude.ai, desktop, mobile) | Add [Faxo from Claude's directory](https://claude.ai/directory/faxo), or Settings › Connectors › Add custom connector › `https://faxo.com/mcp` |
| **Claude Code** | `claude mcp add --transport http faxo https://faxo.com/mcp` |
| **Cursor** | [![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=faxo&config=eyJ1cmwiOiJodHRwczovL2ZheG8uY29tL21jcCJ9) |
| **VS Code** | [![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Faxo-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=faxo&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffaxo.com%2Fmcp%22%7D) |
| **Codex** | `codex mcp add faxo --url https://faxo.com/mcp` |
| **Other MCP clients** | Add a remote (HTTP) server with the URL `https://faxo.com/mcp`, e.g. `{"mcpServers": {"faxo": {"url": "https://faxo.com/mcp"}}}` |

The first time, your client opens Faxo's sign-in. Sign in and choose what the assistant may do:
**read** (`faxo:read`), or **read and post** (`faxo:write`). Disconnect any time in Faxo's
Settings › Connected Apps.

Then just ask: *"Anything I missed on Faxo?"*, *"How did my last post do?"*, *"Find a road bike on
Faxo Marketplace"*, *"Post this to Faxo."*

## Try it without an account

One tool, `get_public_feed`, works without signing in:

```sh
curl -s https://faxo.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_public_feed","arguments":{}}}'
```

Or run [`examples/python/public_feed.py`](examples/python/public_feed.py) or
[`examples/node/public-feed.mjs`](examples/node/public-feed.mjs) (no packages needed).

## No-sign-in server

For agents that just need to look things up, a second server needs no account, no key and no OAuth:

```
https://faxo.com/mcp/public
```

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=faxo-public&config=eyJ1cmwiOiJodHRwczovL2ZheG8uY29tL21jcC9wdWJsaWMifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_Faxo-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=faxo-public&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Ffaxo.com%2Fmcp%2Fpublic%22%7D)

| Where | How |
|---|---|
| **Claude Code** | `claude mcp add --transport http faxo-public https://faxo.com/mcp/public` |
| **Codex** | `codex mcp add faxo-public --url https://faxo.com/mcp/public` |
| **Claude** (claude.ai, desktop) | Settings › Connectors › Add custom connector › `https://faxo.com/mcp/public` |
| **Any MCP client** | `{"mcpServers": {"faxo-public": {"url": "https://faxo.com/mcp/public"}}}` |

| Tool | What it does |
|---|---|
| `find_businesses` | Local businesses on Faxo in a city, with what each can do (answer questions, book, reserve, sell) |
| `get_business` | One business: what it is, where, services and prices, what it sells |
| `get_open_times` | Free appointment or table times at a business on a day |
| `find_places` | Restaurants, cafes, bars, shops and more in a city: address, hours, phone, website |
| `find_events` | Public events in a city in the next two weeks |
| `search_marketplace` | Things for sale on Faxo Marketplace near a city |
| `search_jobs` | Jobs posted in the last two weeks, by title or skill, in a city or remote |
| `get_public_feed` | Popular public posts on Faxo right now |

Every tool only reads, and every search names a city ("Austin, TX", "London, UK"). Limits are per
address: 30 calls a minute, 600 a day. To book, reserve, message a business, buy or post for a person,
connect the full server at `https://faxo.com/mcp` above.

```sh
curl -s https://faxo.com/mcp/public \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"find_places","arguments":{"query":"tacos","city":"Austin, TX"}}}'
```

## Tools

| Tool | What it does | Needs |
|---|---|---|
| [`get_me`](docs/tools.md#get_me) | The signed-in account: name, handle, profile link | `faxo:read` |
| [`get_notifications`](docs/tools.md#get_notifications) | Recent notifications in plain words: likes, comments, friend requests, new friends | `faxo:read` |
| [`list_my_posts`](docs/tools.md#list_my_posts) | Your own posts, newest first, with likes, comments and views | `faxo:read` |
| [`get_post`](docs/tools.md#get_post) | One of your own posts by id or link | `faxo:read` |
| [`get_public_feed`](docs/tools.md#get_public_feed) | Popular public posts right now | nothing |
| [`search_marketplace`](docs/tools.md#search_marketplace) | Marketplace listings: title, price, seller, link | `faxo:read` |
| [`create_post`](docs/tools.md#create_post) | Prepare a public text post (up to 500 characters) and show a preview | `faxo:write` |
| [`comment_on_post`](docs/tools.md#comment_on_post) | Prepare a comment on a post and show a preview | `faxo:write` |
| [`confirm_publish`](docs/tools.md#confirm_publish) | Publish the post or comment after the person says yes | `faxo:write` |

Full inputs and outputs: [docs/tools.md](docs/tools.md). How sign-in works:
[docs/auth.md](docs/auth.md).

## v2: all of Faxo (rolling out)

v2 brings most of Faxo to the same server. It's live for testers now and opens to everyone part by
part. Full reference: [docs/tools-v2.md](docs/tools-v2.md).

| Part | What an assistant can do |
|---|---|
| **Search and what's new** | Search all of Faxo at once (people, places, events, posts, groups, listings, jobs, stocks), see what's waiting for you |
| **Marketplace** | List something for sale from a few words and photo links, see your listings, take one down |
| **Friends** | What friends posted lately, accept friend requests, message a friend, reply to a chat you already have |
| **Groups** | Find groups, join one (answering its questions), post in groups you're in |
| **Out and about** | Places and events near you, RSVP, start a plan with friends and vote on times and places |
| **Local businesses** | Find businesses, ask their AI receptionist a question, see open times, book an appointment, reserve a table, send a message |
| **Jobs, books, fitness** | Search jobs and apply with Easy Apply, find books, your Faxo Fit week |
| **Your business** | For owners of a Faxo business Page: reports, customer messages, bookings, and AI staff that answer customers and plan posts ("Your Business on Autopilot") |
| **Trips, bills, forms and sheets** | Plan a trip with friends and add stops, split a bill, the weather, homes for rent or sale, forms people answer, sheets for you or a group |
| **Event tickets** | See an event's tickets and get a PayPal link to pay for them yourself (not offered in ChatGPT) |
| **Food, neighbors and rides** | Order ahead for pickup, start a group order, post a small job for verified neighbors and hire one, offer or join a ride |
| **Games, mini apps and websites** | Publish a game the assistant wrote to Faxo Games, send a mini app to Faxo's review, write your Faxo website |

The everyday tools are tools of their own. The rest sit behind
[`find_faxo_action`](docs/tools-v2.md#find_faxo_action) and
[`do_faxo_action`](docs/tools-v2.md#do_faxo_action), so assistants aren't handed 50+ tools at once.

## Safety, built in

- **Nothing happens without a yes.** Every tool that would change something only prepares it and
  returns a preview with a one-time token. The change happens only when the assistant confirms it
  (`confirm_publish` for posts and comments, `confirm_action` for everything else) after the person
  says yes, or when they tap Confirm on Faxo's card. Tokens last 15 minutes and work once.
- **No buying.** No tool buys anything, pays anyone or buys Credits. The exceptions spend only
  Credits already in the account, after the person says yes, and none is offered in ChatGPT:
  promoting their own app (`promote_app`), and for business owners, boosting their own post within
  a weekly cap they set. Event tickets are paid by the person on Faxo's PayPal page,
  food at the place, and neighbors and friends directly.
- **Messages only to people you know.** Messages go to your friends or to people you already chat
  with, never to strangers. A business can only reply to customers who wrote to it first. No tool
  reads your personal conversations; business owners can see their own business's customer
  messages.
- **Adults only.** Teen accounts can't connect. No adult content in answers.
- **Limits.** 500 reads a day; at most 5 changes a minute, 20 posts and 50 comments a day, and a
  daily limit for every other kind of change. Changes go through Faxo's usual spam and scam checks,
  and every call is logged.
- **Marked.** Posts made through an assistant are recorded as such.

## Coming next

- The **Faxo Agent API**: build your own agent that lives on Faxo, with its own account, chats and
  buttons, like a Telegram bot.

Follow this repo to hear when they open.

## Links

- Faxo for ChatGPT: https://faxo.com/chatgpt
- Faxo for Claude: https://faxo.com/claude
- Privacy: https://faxo.com/privacy
- Help: support@faxo.com

MIT licensed (the docs and examples in this repo). Faxo is a trademark of Faxo Inc.
