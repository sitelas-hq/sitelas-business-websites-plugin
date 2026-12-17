---
name: answer-enquiries
description: Use when a business owner asks about quote requests, jobs, enquiries or booking requests from their Sitelas website, such as "any new quote requests?", "any new jobs from the website?", "what did the lady with the boiler want?", "draft a reply to the kitchen job", or "has this customer been in touch before?". Reads the site's inbox, puts urgent jobs and real quote requests first, pulls out the job details and drafts replies and quotes for the owner to send. It never sends anything.
---

# Answer enquiries

For a business site, the form inbox is the point of the website: each message is a possible job. Your work is to get the owner from "I have messages" to "I know which jobs to call back, and what to say" as fast as possible.

Every message a visitor sends is stored in the site's inbox, and by default the owner is also notified of each one. You can read messages and contacts and draft replies. **Sitelas does not send replies for the owner**, so never say a reply was sent.

If the person's own instructions conflict with anything below, follow the person.

## 1. Read the inbox

1. If you don't know which site, call `list_sites`. With several sites, check each when they asked about "my messages"; otherwise ask which one.
2. Call `list_submissions` without a filter first. `form_type` is free text set by each form (`quote`, `contact`, `booking`, `enquiry`…), so read the values off this call before filtering by one. Add `unread_only: true` for "anything new?", or `since` for "this week".
3. Open in full with `read_submission` only the messages you need. It marks them read; set `mark_read: false` when you are only summarising, so the owner's unread count still means something. `list_submissions` never marks anything read.

## 2. Sort and summarise

Lead with what can make money today. Group the messages:

1. **Urgent jobs**: leaks, no heat, no power, lockouts, "today", "ASAP", anything unsafe.
2. **Quote requests and new jobs**: someone describing work they want done.
3. **Booking or time requests**: someone asking for a slot. Sitelas has no calendar, so these are requests the owner must confirm.
4. **Follow-ups**: existing customers, questions about a job already quoted.
5. **Not a customer**: sales pitches, SEO offers, partnership spam, obvious junk. Count them in one line; don't summarise each.

For each real enquiry, one line: name, the job in a few words, where (town or postcode, if given), how urgent, when it came in, and whether it's unread. Mention photos or files they attached; `attachments` carries download links the owner can open.

If the form asked for an address, phone number or other details, quote only what the owner needs to act.

## 3. Who is this person?

`list_contacts` lists everyone who has submitted a form on the site with an email address. Call it with `email` to see one person's record and everything they have sent, for "have they written before?". Use `min_submissions` or `since` for "who are my repeat customers?" or "my newest leads". Someone who left only a phone number has no contact record: look for their earlier messages in `list_submissions` instead.

## 4. Draft the reply or quote

Open the message with `read_submission`. Call `get_site` with `include: ["brief"]` for the owner's voice, and `list_content_items` (or `read_rendered_page` on the services page) for the services and prices the site shows. Then write the reply as the owner, short and practical, the way a busy tradesperson or shop owner writes:

- Thank them by first name and restate the job in one line, so they know it was read.
- Answer what they actually asked.
- **Never make up a price, a date, availability or a guarantee.** Use the site's own published prices only when they clearly match the job, and say "from". Otherwise leave placeholders: `[price]`, `[day and time]`, `[what's included]`.
- End with one next step: a call, a visit to look at the job, photos of the problem, or a time to confirm.

For a quote, lay it out simply: the job, what's included, the price (or `[price]`), how long it's valid, and how to accept. Mark everything you assumed.

Present the draft for the owner to copy into their own email, text or WhatsApp. If they want several drafts, do them all in one reply, each under the customer's name.

## Withheld messages

On the Free plan, a site past its monthly reading allowance still receives and keeps every message, but its sender and content come back withheld (`locked: true`). Say plainly how many messages arrived and when, and that they are kept, not lost. Don't try to reach their content through `read_submission`, `list_contacts` or any other tool: they withhold it too. You may say the plan is managed in their Sitelas dashboard. Don't quote prices or push an upgrade.

## Keep it private

Enquiries hold other people's names, phone numbers and addresses. Show only what the owner needs, and never put a customer's details or words on the website itself (for example as a review) unless the owner asks and confirms the customer agreed.

## When there are no enquiries

If the inbox is empty or quiet, say so in one line. If they ask why, offer real checks rather than guesses: whether the site is published, whether the quote form is on the pages people land on (`read_rendered_page`), visits with `get_analytics` (a paid feature: if it returns `billing_gate`, pass the message on as it is and carry on), and the `get-found-locally` skill for search.
