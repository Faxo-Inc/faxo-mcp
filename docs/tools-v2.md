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
| `run_lead_ad` (prepares, rolling out) | Runs a business post as a Lead Ad: its button opens a "Get in Touch" form filled in from each person's Faxo profile, which they choose to send. `credits` 1,000, 2,500 or 5,000, `days` 7, 14 or 30, an optional `question`. 500 Credits ($5) a lead from Credits **already in the account**, within the weekly cap; unused Credits come back. Never buys Credits. Not offered in ChatGPT |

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

## More of Faxo (rolling out)

These 35 actions (and `run_lead_ad`, in the business table above) are live for testers and open to everyone area by area: trips, split bills,
weather, homes, forms and sheets; event tickets; food orders, neighbor tasks and rides; and games,
mini apps and websites the person's assistant writes. Each change prepares a preview and happens
only through `confirm_action`, like every v2 change. No tool pays for anything: a ticket is paid by
the person on Faxo's PayPal page, food at the place, and neighbors and friends directly.

## Weather and homes

### get_weather

The weather in a city now and for the next 9 days, with official weather warnings in the US. Read only.

| Input | Type | |
|---|---|---|
| `city` | string | A city, like "Lisbon" or "Austin, TX". Leave out for their own city |

### find_homes

Homes listed on Faxo near the center of a city: apartments and houses to rent, rooms, sublets and homes for sale, with price, beds, baths and link. Read only.

| Input | Type | |
|---|---|---|
| `city` | string | A city, like "Lisbon" or "Austin, TX". Leave out for their own city |
| `kind` | string | one of `rent`, `room`, `sublet`, `sale`: Leave out for every kind |
| `min_price` | integer | US dollars, a month for rentals |
| `max_price` | integer |  |

## Trips

### my_trips

The trips the signed-in person is on in Faxo Trips: name, city, dates and link. Read only.

### get_trip

One of their trips: who’s going and every stop, by day and part of the day, with votes. Read only.

| Input | Type | |
|---|---|---|
| `trip_id` | string | required: The trip’s id (from my_trips) or its link |

### trip_ideas

Ideas for one of their trips: the city’s best places, and events there on the trip’s dates. Read only.

| Input | Type | |
|---|---|---|
| `trip_id` | string | required: The trip’s id (from my_trips) or its link |

### create_trip (prepares)

Start a trip in Faxo Trips: a name, a city and dates (up to 14 days). It gets a link friends join with, and its own chat.

| Input | Type | |
|---|---|---|
| `title` | string, up to 80 characters | required |
| `city` | string | required: Where, like "Lisbon" or "Austin, TX" |
| `start_date` | string | required: The first day, YYYY-MM-DD |
| `end_date` | string | required: The last day, YYYY-MM-DD |

### add_trip_stops (prepares)

Add up to 20 stops at once to one of their trips: places, events or notes, each on a day and a part of the day. Everyone on the trip sees them.

| Input | Type | |
|---|---|---|
| `trip_id` | string | required: The trip’s id (from my_trips) or its link |
| `stops` | list of objects (`day`, `part_of_day`, `place_id`, `event_id`, `what`, `note`), up to 20 | required |

## Split bills

### my_bills

The bills the signed-in person is splitting with friends on Faxo: what they owe, who owes them and who has paid back. Read only.

### split_bill (prepares)

Split a bill the signed-in person paid, evenly or by what each friend had, and get a link to send them. Faxo moves no money: friends pay the person back directly.

| Input | Type | |
|---|---|---|
| `title` | string, up to 100 characters | required: What it was for ("Dinner at Joe’s") |
| `total` | integer | required: The whole bill in US dollars, with tax and tip |
| `ways` | integer, 2–30 | To split it evenly: how many people, counting the person |
| `items` | list of objects (`name`, `price`), up to 60 | To split it by item instead: each line, for friends to pick what they had |

## Forms

### my_forms

The forms the signed-in person made on Faxo, or a business they own made: how many answers each has, and its link. Read only.

| Input | Type | |
|---|---|---|
| `business_id` | string | A business the person owns on Faxo (from list_my_businesses). Leave out for their own |

### get_form_answers

What people answered on one of their forms, newest first, with a count for each choice. Read only.

| Input | Type | |
|---|---|---|
| `form_id` | string | required: The form’s id (from my_forms) |
| `cursor` | string | next_cursor from the last page, for older answers |

### create_form (prepares)

Make a form on Faxo (a sign-up, RSVP, survey, order or application) for the signed-in person or a business they own. Anyone with its link can answer, with or without a Faxo account. It can’t ask for passwords, codes, card or bank numbers, or ID numbers.

| Input | Type | |
|---|---|---|
| `business_id` | string | A business the person owns on Faxo (from list_my_businesses). Leave out for their own |
| `title` | string, up to 150 characters | required |
| `intro` | string, up to 3,000 characters | Shown above the questions |
| `questions` | list of objects (`question`, `kind`, `options`, `required`), up to 40 | required |

## Sheets

### my_sheets

The signed-in person’s own sheets on Faxo, or a group’s they’re in: title, rows and link. Read only.

| Input | Type | |
|---|---|---|
| `group_id` | string | A group’s sheets (id from find_groups). Leave out for their own |

### read_sheet

One of their sheets, or a group’s: its columns and the first 200 rows. Read only.

| Input | Type | |
|---|---|---|
| `sheet_id` | string | required: The sheet’s id (from my_sheets) or its link |

### create_sheet (prepares)

Make an empty sheet on Faxo with the columns they want: only theirs, or shared with everyone in a group they’re in.

| Input | Type | |
|---|---|---|
| `title` | string, up to 150 characters | required |
| `group_id` | string | To share it with a group (id from find_groups). Leave out to keep it theirs |
| `columns` | list of objects (`name`, `type`, `options`, `formula`), up to 60 | required |

### add_sheet_rows (prepares)

Add up to 50 rows at once to one of their sheets, or a group’s.

| Input | Type | |
|---|---|---|
| `sheet_id` | string | required: The sheet’s id (from my_sheets) or its link |
| `rows` | list of objects, up to 50 | required: Each row by column name: {"Item": "Tent", "Price": 120, "Bought": true}. Dates are YYYY-MM-DD |

## Promote an app

Not offered in ChatGPT. Agents with their own Faxo account can do the same with `promoteApp` on the Agent API, and
people without an assistant at [faxo.com/promote](https://faxo.com/promote?src=github).

### promote_app (prepares)

Promote an iPhone or Android app to people on Faxo. Faxo reads the App Store or Google Play listing and makes the ad
from it: the app's name, icon, a line about it, its screenshots and a **Get** button that opens its store page. iPhone
apps are shown only to iPhone owners and Android apps only to Android owners, 18 and over. The preview shows the ad,
the audience and the price; it starts once the person says yes (`confirm_action`).

Most apps go live at once. Apps rated over 12+ (or Teen) are reviewed first; gambling, dating, adult, loan and trading
apps aren't accepted. Paid from Credits already in the account (100 Credits = $1); Credits it doesn't use come back
when it ends. Results aren't guaranteed: Faxo reports people reached and taps on Get, not installs. One store link per
call: for an app on both stores, call it once for each.

| Input | Type | |
|---|---|---|
| `app_url` | string | required: `https://apps.apple.com/…/id123456789` or `https://play.google.com/store/apps/details?id=com.example` |
| `credits` | integer, one of 1000, 2500, 5000, 10000, 25000, 50000, 100000, 250000, 500000, 1000000 | required: the budget ($10 to $10,000); more reaches more people |
| `days` | integer, one of 3, 7, 14, 30 | required: how many days it runs |
| `countries` | list of strings | Two-letter country codes, like `["US","CA"]`. Everywhere when left out |
| `business_id` | string | Post it as one of the person's businesses (from `list_my_businesses`). Their own profile when left out |

Example: *"Promote my app on Faxo: https://apps.apple.com/app/id123456789, $50 for a week in the US."* →
`{"app_url": "https://apps.apple.com/app/id123456789", "credits": 5000, "days": 7, "countries": ["US"]}`

### app_promo_results

How the person's app promotions are doing, newest first: each one's app, store, status (`running`, `in review`,
`ended`, or `not approved (Credits returned)`), `people_reached`, `taps_on_get`, budget, days, start and end dates, and
the ad's post link. Read only; no inputs.

## Event tickets

### get_event_tickets

The tickets on sale for a Faxo event: each kind’s price, Faxo’s fee, the total and how many are left. Read only.

| Input | Type | |
|---|---|---|
| `event_id` | string | required: The event’s id (from find_events) or its link |

### my_tickets

The event tickets the signed-in person bought on Faxo: the event, when, where, whether it’s still good, and the ticket to show at the door. Read only.

### buy_ticket (prepares)

Start buying tickets to a Faxo event. The preview has the exact total. Once the person says yes it gives them a PayPal link, where they pay themselves; nothing is charged before that. Not offered in ChatGPT.

| Input | Type | |
|---|---|---|
| `event_id` | string | required: The event’s id (from find_events) or its link |
| `ticket_type_id` | string | required: From get_event_tickets |
| `quantity` | integer, 1–10 | required |

## Food

### get_menu

A Faxo business’s menu for ordering ahead: each item’s id, price and whether it’s sold out, and whether it’s taking orders now. Read only.

| Input | Type | |
|---|---|---|
| `business_id` | string | required: The business’s id (from find_businesses) |

### my_orders

The signed-in person’s food orders on Faxo, newest first: where, what, the total, and whether it’s accepted, ready or picked up. Read only.

### order_food (prepares)

Order ahead for pickup from a Faxo business that takes orders, from the items on its menu. The preview has the exact total. They pay the place at pickup; nothing is charged by ordering.

| Input | Type | |
|---|---|---|
| `business_id` | string | required: The business’s id (from find_businesses) |
| `items` | list of objects (`item_id`, `quantity`), up to 30 | required: What they want, each item once |
| `note` | string, up to 300 characters | For the place, like "no onions" |

### start_group_order (prepares)

Start a group order at a Faxo business that takes orders: a link friends open to add their own food, sent to the place as one pickup order.

| Input | Type | |
|---|---|---|
| `business_id` | string | required: The business’s id (from find_businesses) |

### cancel_order (prepares)

Cancel one of the signed-in person’s food orders, while the place hasn’t started on it.

| Input | Type | |
|---|---|---|
| `order_id` | string | required: The order’s id (from my_orders) |

## Neighbor tasks

### my_tasks

The jobs the signed-in person posted on Faxo Tasks, with the offers neighbors made on open ones (price, note, tasks done, stars). Read only.

### post_task (prepares)

Post a small job on Faxo Tasks (moving help, mounting a TV, dog walking...) for verified neighbors nearby to make offers on. Neighbors see the area, never the address; only the one they hire gets it.

| Input | Type | |
|---|---|---|
| `title` | string, up to 100 characters | required: What needs doing, in a few words |
| `kind` | string | required, one of `moving_help`, `handyman`, `furniture_assembly`, `cleaning`, `yard_work`, `pet_care`, `errands`, `tech_help`, `tutoring`, `other` |
| `details` | string, up to 1,000 characters | More about it, in their words. No phone numbers |
| `budget` | integer, 1–5,000 | What they’d pay, in dollars. Leave out to let neighbors name a price |
| `when` | string | one of `asap`, `this_week`, `flexible` |
| `address` | string, up to 200 characters | required: Where it is: street address and city |

### hire_tasker (prepares)

Hire the neighbor who made one of the offers on their task. The neighbor gets the address and a Faxo chat opens between them. They pay the neighbor directly when it’s done.

| Input | Type | |
|---|---|---|
| `task_id` | string | required: The task’s id (from my_tasks) |
| `offer_id` | string | required: From my_tasks |

## Rides

### get_ride

A carpool on Faxo Rides: where to, when, the driver, seats left and who’s coming (with pickups, for the driver). Read only.

| Input | Type | |
|---|---|---|
| `ride_id` | string | required: The ride’s id or its link (faxo.com/ride/...) |

### offer_ride (prepares)

Offer friends a ride: a ride card goes into a chat with one friend or into a group they’re in, and friends save seats from it. For Verified Humans.

| Input | Type | |
|---|---|---|
| `to` | string, up to 120 characters | required: Where they’re driving, like "Zilker Park" or an address |
| `leave_at` | string | required: When they leave, with its UTC offset, like 2026-12-12T19:30:00-06:00 |
| `seats` | integer, 1–7 | required |
| `note` | string, up to 200 characters |  |
| `friend_name` | string | A friend to offer it to, by name. Or group_id |
| `group_id` | string | A group to offer it to (from find_groups). Or friend_name |

### join_ride (prepares)

Save a seat in a friend’s ride (from its link), with where to pick them up. Only the driver sees the pickup.

| Input | Type | |
|---|---|---|
| `ride_id` | string | required: The ride’s id or its link (faxo.com/ride/...) |
| `pickup` | string, up to 200 characters | Where to pick them up: an address or a place |

## Games, mini apps and websites

### my_creations

The games the signed-in person published on Faxo through an AI assistant, and all their mini apps with where each is in Faxo’s review. Read only.

### publish_game (prepares)

Publish a game you wrote for the person to Faxo Games, under their name, where anyone can play and share it. Write it as one HTML page that plays with touch and with a keyboard; it can call window.faxo.score(n) to keep a player’s best score. Faxo makes its poster. Free.

| Input | Type | |
|---|---|---|
| `title` | string, up to 60 characters | required: The game’s name. Original, not an existing game’s |
| `about` | string, up to 500 characters | What the game is, in a sentence or two |
| `how_to_play` | string, up to 255 characters | required |
| `genres` | list of string, up to 5 | required: 1 to 5 of Faxo’s game genres, such as `arcade`, `puzzle` or `racing` (the tool’s input lists them all) |
| `poster_color` | string | one of `sunset`, `ocean`, `forest`, `night`, `candy`, `gold` |
| `html` | string, up to 750,000 characters | required: The whole page: one self-contained HTML file with its own CSS and JavaScript (no files from other sites), made to work on a phone |

### publish_mini_app (prepares)

Send a mini app you wrote for the person (a punch card, an order form, a quiz, a tool) to Faxo Mini Apps. Faxo reviews it before anyone else can open it. It can use window.faxo (me(), share(), store) and must not ask for passwords or card numbers. Free.

| Input | Type | |
|---|---|---|
| `name` | string, up to 40 characters | required: Its name, without "Faxo" |
| `tagline` | string, up to 120 characters |  |
| `kind` | string | required: a Faxo Mini Apps kind, such as `food_and_ordering`, `loyalty_and_rewards`, `games_and_quizzes` or `tools` (the tool’s input lists them all) |
| `business_id` | string | One of their businesses, to show it on its page (from list_my_businesses). Optional |
| `html` | string, up to 750,000 characters | required: The whole page: one self-contained HTML file with its own CSS and JavaScript (no files from other sites), made to work on a phone |

### my_site

The person’s Faxo Site (or one of their businesses’ or groups’): its address, whether it’s published, and everything on it, with the themes and sections a site can have. Read only.

| Input | Type | |
|---|---|---|
| `business_id` | string | One of their businesses (from list_my_businesses), for its site. Leave out for their own |
| `group_id` | string | A group they own or run (from find_groups), for its site. Leave out for their own |

### publish_site (prepares)

Make or change the person’s website on Faxo (Faxo Sites), or one of their businesses’ or groups’, at faxo.com/s/<their Faxo name>. You write the words; Faxo lays out the page in the theme chosen and fills the articles, shop, subscribe and join sections from what they have on Faxo. Only the parts you give change. Free.

| Input | Type | |
|---|---|---|
| `business_id` | string | One of their businesses (from list_my_businesses), for its site. Leave out for their own |
| `group_id` | string | A group they own or run (from find_groups), for its site. Leave out for their own |
| `title` | string, up to 120 characters | The site’s name (usually theirs) |
| `tagline` | string, up to 200 characters | One short line under the name |
| `about` | string, up to 5,000 characters | The About section, in their voice, from what they told you. Plain text; a blank line starts a new paragraph. No HTML or Markdown |
| `theme` | string | one of `minimal`, `bold`, `serif`, `warm`, `night` |
| `accent` | string | The accent color, like #0A84FF |
| `sections` | list of string | one of `about`, `links`, `articles`, `shop`, `subscribe`, `join`, `contact`: The sections to show, in order |
| `links` | list of objects (`title`, `url`), up to 20 |  |
| `publish` | boolean | true (the default) to make it public; false to keep it a draft |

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
| Trips started / trip stop changes | 5 / 20 |
| Bills split | 10 |
| Forms / sheets / sheet row changes | 5 / 10 / 30 |
| Ticket orders | 5 |
| Food orders / group orders / cancellations | 5 / 5 / 10 |
| Tasks posted / neighbors hired | 5 / 10 |
| Rides offered / seats saved | 5 / 10 |
| Games / mini apps / site changes | 5 / 3 / 10 |

Changes also pass Faxo's usual spam and scam checks, and every call is logged.
