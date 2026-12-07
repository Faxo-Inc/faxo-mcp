# Faxo MCP tools: v2, all of Faxo

v2 brings most of Faxo to the same server and sign-in (`https://faxo.com/mcp`): selling on
Marketplace, friends, groups, places and events, jobs, plans, booking and reserving at local
businesses, and business owners' AI staff.

**Status: rolling out.** These tools are live for testers now and open to everyone as each part is
turned on. Until then, a client only sees the [v1 tools](tools.md). Your client finds out which
tools it has the usual way, with `tools/list`.

## How a change works: prepare, then confirm

No v2 tool changes anything on its own. A tool that would change something only **prepares** it.
It checks the details and returns a preview of exactly what will happen, plus a one-time
`confirm_token`. Nothing happens yet.

```json
{ "status": "needs_confirmation", "confirm_token": "…",
  "preview": { "action": "Message a Friend", "to": "Kim Park", "text": "Running 10 minutes late!" },
  "next_step": "…" }
```

The assistant shows the person the preview. Only after they say yes does it call `confirm_action`
with the token. Where the client shows Faxo's confirm card, the person can also tap **Confirm** on
it. If they want changes, the assistant calls the tool again with the new details.

### confirm_action

Does a change that was prepared and shown to the person. Scope `faxo:write`. `destructiveHint: true`,
so assistants also ask before running it.

| Input | Type | |
|---|---|---|
| `confirm_token` | string | required: the `confirm_token` from the preview |

```json
{ "status": "done", "result": "…" }
```

A token works once, for 15 minutes, only for the account that prepared it, and counts against that
kind of change's daily limit. Posts and comments from v1 keep their own `confirm_publish`.

Tools that prepare a change are titled "Prepare: …" and need `faxo:write`. Reads need `faxo:read`.
When a tool refuses (a limit, nothing found, not allowed), it returns `isError: true` with
`{"errors": [{"message": "…"}]}`, written to be shown to the person as it is.

## Finding the rest: find_faxo_action and do_faxo_action

With everything on there are more than 50 tools, more than an assistant picks from well. So the
everyday ones are tools of their own, and the rest sit behind two tools. (When a person has 14 or
fewer v2 tools, they're all tools of their own and these two don't appear.)

**Tools of their own:** `search_faxo`, `whats_waiting`, `find_places`, `find_events`,
`create_listing`, `my_listings`, `message_friend`, `get_friends_activity`, `find_groups`,
`post_in_group`, `list_my_businesses`, `ask_business`, `book_appointment`, `reserve_table`.

### find_faxo_action

Finds Faxo actions that fit what the person wants, from a few words. Scope `faxo:read`. Read only.

| Input | Type | |
|---|---|---|
| `query` | string | What the person wants, e.g. `"accept friend request"` |

```json
{ "actions": [
  { "name": "accept_friend_request", "what_it_does": "…", "changes_something": true,
    "arguments": { "properties": { "name": { "type": "string" } }, "required": ["name"] } }
] }
```

Up to 6, best first. When nothing matches, it lists every action and says so in `note`.

### do_faxo_action

Runs one action by name, exactly as if its tool were called: the same checks, limits and
prepare-then-confirm step. Scope `faxo:read`, plus `faxo:write` to confirm a change.

| Input | Type | |
|---|---|---|
| `name` | string | required: the action's name |
| `arguments` | object | its arguments, as `find_faxo_action` lists them |

---

## Selling on Marketplace

### my_listings

The person's Marketplace listings that are still up, newest first: title, price, category, whether
it's in review or listed, and its link. Read only.

### create_listing (prepares)

List something for sale near where the person lives. New listings are reviewed before others see
them.

| Input | Type | |
|---|---|---|
| `title` | string, up to 80 characters | required: brand and model first when known |
| `price` | integer, 0–1,000,000 | required: asking price in whole dollars (0 for free) |
| `category` | string | required: one of `general`, `furniture`, `household`, `appliances`, `electronics`, `computers`, `phones`, `clothing`, `jewelry`, `beauty`, `baby_kids`, `toys_games`, `video_games`, `books`, `music_cds`, `musical_instruments`, `photo_video`, `art`, `antiques`, `collectibles`, `sporting_goods`, `bikes`, `tools`, `building_materials`, `farm_garden`, `tickets`, `cars_trucks`, `auto_parts`, `motorcycles`, `boats`, `rvs`, `free` |
| `description` | string, up to 2,000 characters | required: what it is and its condition, in the seller's words |
| `photo_urls` | list of string, up to 4 | https links to JPEG, PNG or WebP photos |

### remove_listing (prepares)

Take one of the person's listings down (sold, or no longer for sale).

| Input | Type | |
|---|---|---|
| `listing_id` | string | required: the listing's id or link |

## Friends

### get_friends_activity

Posts the person's friends made recently, newest first, or one friend's by name. Read only.

| Input | Type | |
|---|---|---|
| `hours` | integer, 1–168 | default 24 |
| `friend_name` | string | one friend's posts only |

### list_friend_requests

Friend requests waiting for the person: who, how many friends in common, and their profile. Read only.

### message_friend (prepares)

A message to one of the person's Faxo friends, from them, in Faxo messages. Friends only.

| Input | Type | |
|---|---|---|
| `name` | string | required: the friend's name as Faxo shows it, e.g. `"Kim Park"` or `"Kim"` |
| `text` | string, up to 2,000 characters | required: the message exactly as it should be sent |

### accept_friend_request (prepares)

Accept a friend request by the sender's name. (There's no tool to send friend requests.)

| Input | Type | |
|---|---|---|
| `name` | string | required: the name of the person who sent the request |

## Groups

### find_groups

Find groups by topic or name: name, members, public or private, whether the person is in it, and
whether it lets people in at once. Read only.

| Input | Type | |
|---|---|---|
| `query` | string | required: a few words, e.g. `"road cycling austin"` |

### join_group (prepares)

Join a group. Open groups let the person in at once; others send a request to the admins.

| Input | Type | |
|---|---|---|
| `group_id` | string | required: from `find_groups` |
| `answers` | list of string | answers to the group's join questions, in order |

### post_in_group (prepares)

A text post in a group the person is in. Some groups review posts before they show.

| Input | Type | |
|---|---|---|
| `group_id` | string | required: from `find_groups` |
| `text` | string, up to 2,000 characters | required: the post exactly as it should appear |

## Local businesses (the customer's side)

### find_businesses

Local businesses near the person or in a city, with what each can do through Faxo: answer
questions, book appointments, reserve tables, sell online. Sorted by relevance, never by who pays.
Read only.

| Input | Type | |
|---|---|---|
| `what` | string | required: e.g. `"barber"` or `"thai food"` |
| `city` | string | e.g. `"Austin, TX"`; default: where the person lives |

### get_business

A business's details: what it is, where, its services with length and price, what it sells, and
what it can do through Faxo. Read only.

| Input | Type | |
|---|---|---|
| `business_id` | string | required: from `find_businesses` |

### ask_business

Ask a business a question (hours, prices, parking…). Its Faxo AI receptionist answers from what the
business told Faxo. Read only.

| Input | Type | |
|---|---|---|
| `business_id` | string | required |
| `question` | string, up to 600 characters | required |

### get_open_times

Free times at a business on a day, for an appointment (give `service_id`) or a table (give `party`).
Times are the business's local time; each one's `at` is what `book_appointment` and
`reserve_table` take. Read only.

| Input | Type | |
|---|---|---|
| `business_id` | string | required |
| `date` | string | `YYYY-MM-DD`; default today there |
| `service_id` | string | from `get_business` |
| `party` | integer, 1–50 | |

### book_appointment (prepares)

| Input | Type | |
|---|---|---|
| `business_id` | string | required |
| `service_id` | string | required |
| `at` | integer | required: a time's `at` from `get_open_times` |
| `note` | string, up to 300 characters | |

### reserve_table (prepares)

| Input | Type | |
|---|---|---|
| `business_id` | string | required |
| `party` | integer, 1–50 | required |
| `at` | integer | required: a time's `at` from `get_open_times` |
| `note` | string, up to 300 characters | |

### send_message_to_business (prepares)

A message from the person to a business. It arrives in the business's Faxo messages, where its AI
receptionist or owner answers.

| Input | Type | |
|---|---|---|
| `business_id` | string | required |
| `message` | string, up to 1,000 characters | required |

## Your business ("Your Business on Autopilot")

Only for the owner of a Faxo business Page, and only for their own Pages. `business_id` comes from
`list_my_businesses`.

| Tool | What it does |
|---|---|
| `list_my_businesses` | The person's business Pages, with what each one's AI staff (Receptionist, Social Media Manager, Bookings) are doing |
| `get_business_report` | The week on Faxo: posts, views, likes, comments, messages answered, bookings, sales, boost spending (`week`: `this` or `last`) |
| `list_planned_posts` | Posts the Social Media Manager has planned, and recent ones with their results |
| `list_customer_messages` | Customer conversations, newest first (`limit` 1–50) |
| `list_bookings` | Opening hours, services, and who is booked when |
| `get_ad_results` | Recent boosts: Credits spent, people reached, results, the weekly boost cap |
| `create_business` (prepares) | A new business Page from its `website` and/or a few words (`about`, `name`); reviewed before others see it |
| `turn_on_autopilot` (prepares) | Puts the AI staff to work: `posts_per_week` 3, 5 or 7, `tone`, `ask_first` (default true: each post waits for the owner's OK), `weekly_ad_credits` cap, `notes` |
| `pause_autopilot` (prepares) | Pauses the Social Media Manager and Receptionist; nothing is deleted |
| `post_as_business` (prepares) | A public text post from the business (up to 500 characters) |
| `plan_posts` (prepares) | The Social Media Manager writes the next week of posts |
| `edit_planned_post` (prepares) | `approve`, `skip`, `edit` (new `text`) or `move` (new `time`, ISO 8601) a planned post |
| `reply_as_business` (prepares) | A message from the business to a customer who wrote to it first |
| `update_bookings` (prepares) | Opening `hours` (7 entries, Monday first, like `"9:00-17:00"` or `"closed"`), `services` to add or change, `remove_service_ids`, `taking_bookings` |
| `cancel_booking` (prepares) | Cancels a customer's booking; Faxo messages them a link to book another time |
| `boost_post` (prepares) | Boosts a business post for 1, 3 or 7 days with Credits **already in the account** (100 Credits = $1), within the weekly cap. Never buys Credits. Not offered in ChatGPT |
| `stop_boost` (prepares) | Stops a boost; unused Credits go back. Not offered in ChatGPT |

---

## Faxo actions

The same actions Faxo AI uses inside the app. Tools marked "prepares" return a preview and a
`confirm_token`, and happen only through `confirm_action`.

<!-- Generated by the server's script/mcp/tools_md.rb from Faxo's action list. Paste its output here. -->

### search_faxo

Search all of Faxo at once: people, businesses and places, events, posts (including Faxo games, recipes and videos), groups, Marketplace listings, jobs, stocks and crypto, and the web when Faxo doesn’t have it. Use it for any question about people, things to do, places, products, games, news or facts before answering from memory. Returns numbered results with what each is and its Faxo id.

- **Changes something:** no (`faxo:read`)
- **Who:** Everyone

| Input | Type | |
|---|---|---|
| `query` | string | required: What to search for, in a few words, e.g. "tacos", "star catch", "NVDA", "jazz this weekend" |

### my_fitness

The person’s Faxo Fit: this week’s workouts, minutes and distance, their weekly goal, their streak (weeks in a row) and their last workouts. Use it for "how’s my week", coaching and plans.

- **Changes something:** no (`faxo:read`)
- **Who:** Everyone

### find_books

Find books by title, author, ISBN or a few words of what they want ("cozy mystery", "books like Dune"); also their own shelves show here. Returns up to 6 books with id, author, year, stars on Faxo and which of their shelves it is on. For recommendations, use what you know they loved (their Faxo Memory) and search a few times.

- **Changes something:** no (`faxo:read`)
- **Who:** Everyone

| Input | Type | |
|---|---|---|
| `query` | string | required: Title, author, ISBN or a few words, e.g. "Brandon Sanderson" or "space opera" |

### search_jobs

Search jobs on Faxo by title or skill and place (a city, or "remote"), posted in the last 2 weeks. Returns up to 5 with title, company, place and pay.

- **Changes something:** no (`faxo:read`)
- **Who:** Adults

| Input | Type | |
|---|---|---|
| `query` | string | required: Job title or skill, e.g. "product manager" |
| `where` | string | A city, or "remote"; leave out for anywhere |

### whats_waiting

What is waiting for the person on Faxo right now: people whose messages they haven't read (names), customers waiting on their business Pages, friend requests, new notifications.

- **Changes something:** no (`faxo:read`)
- **Who:** Everyone

### find_places

Restaurants, cafes, bars, shops and other places near the person on Faxo (or in a city they name), with address, hours, live deals and whether the place takes bookings on Faxo.

- **Changes something:** no (`faxo:read`)
- **Who:** Everyone

| Input | Type | |
|---|---|---|
| `query` | string | What kind of place, e.g. "thai food", "coffee", "barber" |
| `city` | string | A city, e.g. "Austin" or "Austin, TX"; leave out for near them |

### find_events

Events on Faxo in the next two weeks near the person (or in a city they name): name, day and time, and place.

- **Changes something:** no (`faxo:read`)
- **Who:** Everyone

| Input | Type | |
|---|---|---|
| `query` | string | A word to match, e.g. "comedy" or "jazz"; leave out for all |
| `city` | string | A city; leave out for near them |

### apply_to_job

Apply to a job posted on Faxo (one marked Easy Apply on Faxo, by its job id) with the person’s Faxo profile and an optional short note to the employer.

- **Changes something:** yes, prepares (confirm with `confirm_action`; `faxo:write`)
- **Who:** Adults

| Input | Type | |
|---|---|---|
| `job_id` | integer | required: The Faxo job id from the job search |
| `note` | string | A short note to the employer in the person’s words; leave out if none |

### rsvp_event

Mark the person as Going to an event on Faxo (by its id from the event search), so they get its reminders and chat.

- **Changes something:** yes, prepares (confirm with `confirm_action`; `faxo:write`)
- **Who:** Everyone

| Input | Type | |
|---|---|---|
| `event_id` | integer | required: The event id from the event search |

### start_plan

Start a plan with people: a title, up to 3 times to vote on and up to 3 places. Faxo friends named are invited in Faxo; for anyone else it returns a link they can vote on without an account.

- **Changes something:** yes, prepares (confirm with `confirm_action`; `faxo:write`)
- **Who:** Everyone

| Input | Type | |
|---|---|---|
| `title` | string | required: What it is, e.g. "Dinner" |
| `times` | list of string | Up to 3 times, in their local time, as "YYYY-MM-DD HH:MM" |
| `friends` | list of string | required: Friends’ names to invite |
| `places` | list of string | Up to 3 place names to vote on; leave out for none |

### reply_to_chat

Send a message to someone the person already has a chat with on Faxo (by name, e.g. from what is waiting), as the person. Only people they already chat with; never someone new.

- **Changes something:** yes, prepares (confirm with `confirm_action`; `faxo:write`)
- **Who:** Everyone

| Input | Type | |
|---|---|---|
| `name` | string | required: The person’s name as Faxo shows it, e.g. "Kim Park" or "Kim" |
| `text` | string | required: The message exactly as it should be sent |

<!-- end of generated section -->

---

## Daily limits

On top of v1's limits (500 reads a day, 5 changes a minute), each kind of change has its own daily
limit per person:

| Change | A day |
|---|---|
| Messages to friends and chats (`message_friend`, `reply_to_chat`) | 40 |
| New listings | 5 |
| Listings taken down | 20 |
| Friend requests accepted | 30 |
| Groups joined | 20 |
| Group posts | 20 |
| Job applications | 10 |
| RSVPs | 20 |
| Plans | 10 |
| Bookings and reservations | 10 |
| Messages to businesses | 20 |
| Business setup (create, autopilot, pause, plan) | 10 |
| Business posts and planned-post edits | 15 |
| Business replies to customers | 60 |
| Business booking changes | 30 |
| Boosts | 5 |

Changes also pass Faxo's usual spam and scam checks, and every call is logged.
