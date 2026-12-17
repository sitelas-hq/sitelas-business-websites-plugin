---
name: build-a-business-website
description: Use when someone wants a website for a local business, trade or small firm, such as "I need a website for my plumbing company", "build a site for my roofing business in Leeds", "make a website for my gym / auto shop / clinic / law office", or "get my business online". Picks a designer-made template for their line of work, fills it with their services, area, phone and quote form, checks every page, and shares a private preview before anything goes live.
---

# Build a business website

The person runs a real business: a trade (plumber, electrician, roofer, HVAC, handyman, landscaper, mover, cleaner, painter, pest control), a local service (salon, spa, gym, trainer, clinic, vet, groomer, auto repair) or a small firm (law, insurance, accounting, mortgage). Their website has one job: make a visitor call or ask for a quote. Every decision below serves that.

If the person's own instructions conflict with anything below, follow the person. If they say "just build it", stop asking and build from what you have.

If any call returns `billing_gate`, pass its message on as it is, don't quote prices or push a plan, and carry on with the rest. Never unpublish another site to make room.

## 0. Check what they already have

Call `list_sites` before you write anything.

- **They have sites.** Name each one with its address and whether it is live or still a draft, then offer the next real step: publish a finished draft, check new enquiries (`answer-enquiries`), change a price or hours (`update-the-business`), or put it on their own domain (`get-found-locally`). Build a new site only if they ask for one.
- **No sites, and no request yet.** Say in one sentence that you can build and publish their business website from this chat, then ask what the business is and where it works. Give two examples close to them, such as "Rivera Plumbing, Austin TX, emergency repairs and water heaters" or "a mobile dog groomer in north Leeds". Don't list features.

## 1. Get the essentials

To build something worth sharing you need:

1. **What they do**, in their words, and the main services.
2. **Where**: the town or city, and the areas they cover.
3. **How customers reach them**: the phone number, and whether they want quote requests, booking requests or just calls.

Nice to have, not required: business name, years in business, licensed or insured, prices or "from" prices, hours, emergency or same-day service, the look they like.

If the first message gives you the trade and the town, ask for the phone number in one short line and start building as soon as they answer (or say to go ahead without it). If more is missing, ask one short question that covers it. Never ask for a brief, a sitemap or a page list.

## 2. Pick the template

Call `find_templates` with:

- `audience`: `local-smb-trade` for trades and home services, `local-smb-service` for salons, gyms, clinics, vets, groomers, auto repair and other visit-or-book services, `b2b-firm` for law, accounting and agency firms, `solo-expert` for one person selling expertise (a therapist, an adviser, a personal trainer).
- `keywords`: the business in the owner's own words ("emergency plumber", "lawn mowing and edging", "nail salon"). This is what lets a plumbing template beat a general one.
- `needs`: what the site must do, such as a quote form, service-area pages, a price list, a gallery of finished jobs, reviews.
- `conversion_goal`: `lead-form` for quote requests, `booking-form` for appointment requests, `contact-only` when they just want calls.

Take the top match unless its `antiCases` describes this business. Don't name templates from memory: the library changes. Use what `find_templates` returns.

**Check a structural match was made for this kind of business.** A `corroborated` match was made for work like theirs. A `structural` match only shares the audience, and can be a design for a different business: a vet clinic for a hair salon, a handyman for a cleaning company. Read the top match's description. If it was made for a visibly different business, or `match_quality` is `weak`, don't build it silently. Tell the owner no design was made for their line of work, and offer the two real options:

- the closest design (say what it was made for), reworded for them; or
- a design made for them without a template: call `get_example_fixtures` with `recipes: "kit"` and `kit_seed` set to the business name, compose each page from the designs it returns, and create the site with `create_site_from_fixture`.

When they want to see the choices, call `find_templates` with `mode: "browse"` and the same `audience`.

If `out_of_scope` lists something they asked for (a cart and checkout, a live booking calendar, customer log-ins), say so before building, with its `instead`.

## 3. Create the draft

Call `create_site_from_template` with `template_slug`, `site_name` (the business name, or a working name they can change) and, only if they named brand colours or fonts, `brand_overrides`. Otherwise the template keeps its own palette.

If the template was made for a different line of work than theirs (a roofing template for a gutter cleaner), its page addresses carry the old trade's words. Get its page paths first with `find_templates` and `slugs: ["<template>"]`, then pass `page_slugs` as `{ "<current path>": "<new path>" }` so addresses say `/services` or `/areas`.

Work from the `manifest` the result returns: it lists every piece of text, form and image. Don't call `get_site` or `get_page` straight after creating, unless the manifest says some pages, sections or collections weren't shown; then make exactly the reads it names.

## 4. Make it theirs, in one pass

**Words.** One `patch_nodes` call covering every page and the header brand name. Write plain, specific copy a customer of this business would trust: what they fix or do, where, how fast, how to reach them. No slogans about passion or excellence. The same call also rewrites the manifest's `content_nodes`: FAQs, banner text and button labels that live in node data, not in text nodes. A template's FAQ answers belong to its sample business (another country's rules, another trade's prices), so rewrite each one for this business or remove the questions you can't answer truthfully.

**Services and areas.** Many business templates keep services, and some keep service areas, as lists. Change them with `list_content_items`, then `edit_content_item` (several in one call with `edits`), `add_content_item` and `delete_content_item`, so each list holds this business's real services and towns and none of the template's. Services and areas kept in these lists are also given to search engines as structured facts once the site is published.

**Phone and calls.** Put their number in the header call button and the contact section as a `tel:` link. If they didn't give one, point those buttons to the quote form instead, relabel them ("Get a quote", not "Call now"), and say so; on pages without the form, link to the page that has it. Never use a made-up number.

**The form.** Keep the template's quote or contact form on the pages it is on, and make its fields fit this business: the template's options (job types, service choices) belong to its sample business. Send `data_patch: { fields: [...] }` on the form's node id in the same `patch_nodes` call, with the complete list (it replaces the old one). Useful fields for a trade: name, phone, email, postcode or town, the job, how urgent, and a photo of the problem (a `file` field). Every message a visitor sends is kept in the site's inbox, and by default the owner is also notified of each one.

**Facts you must not invent.** Never make up reviews, star ratings, review counts, licence or registration numbers, insurance details, years in business, prices, addresses, awards or "trusted by" claims. Where the template shows one of these and you don't have the real one, remove that element, or write the sentence without it. Keep `[bracketed]` fill-ins to the rare spot that can't work without one: visitors see them, and the owner must fill each before publishing.

**Sample reviews are fictional people.** Replace them only with reviews the owner gives you, word for word, with the name as the owner gives it. Without real ones, remove the reviews section with `remove_nodes`, and if the reviews are a list (`list_content_items`), delete its sample items too. Tell the owner reviews can come back once they send a few.

**Images.** `replace_images_from_search`, up to 20 images per call (send the calls together), covering every image in the manifest, including the images in its collection templates. Start each query from the image's `suggested_query` and make it specific to the trade and the job ("plumber fixing kitchen sink pipe", "lawn stripes after mowing"). Never type an image URL from memory. Say plainly that these are stock photos standing in for photos of their own work, vans and team, and offer to put theirs in.

**Search titles.** Set each page's title and description with `update_seo` (`page_slug`) to name the service and the town the way people search, for example "Emergency Plumber in Austin, TX | Rivera Plumbing". The template's titles name its sample business.

**Colours.** Only if they asked for colours: `set_theme` with the new `colors`.

## 5. Check your work

1. Call `review_site` and fix every error it reports, especially `inherited_contact` and `inherited_identity` (the template's phone, email or name), `uncustomized_form`, `uncustomized_content`, `starter_collection_items`, `missing_seo`, `unreadable_text`, `phone_layout` and `broken_widget`.
2. Any answer that hands back a preview link may carry `template_leftovers`. Fix its `contacts` and `names` entries, its `seo` entries with `update_seo` (`page_slug`; one marked `city` needs fixing only if the business isn't in that town), and its `addresses` entries with `update_page` (`new_slug`). Its `placeholders` entries list every `[bracketed]` fill-in still on the site, including any you left on purpose: those go under "Still needed from you" below.
3. Call `read_rendered_page` on every page. Look for anything that still belongs to the template's sample business: another company's name, town, phone, prices, team names, review quotes, FAQ answers, form options for services they don't offer. Those are your unfinished work; fix them.
4. Check the call to action on every page leads somewhere real: a `tel:` link, the form, or a page that exists.

Use `screenshot_page` only to judge how a page looks. If you show a picture of the site, take it this way, never from web search.

## 6. Share the preview and ask

Give the preview link (`preview-….sitelas.com`) and say the public address stays empty until they choose to publish. Then list, briefly:

- **Still needed from you**: every fill-in you left and every element you removed for lack of a real fact (phone, prices, licence number, reviews, their own photos).
- **Guesses I made**, at most four, for them to correct.

Mention that they can also edit by hand at the site's `/edit` address, and that later changes ("add a service", "change Saturday hours") work from this chat.

Ask whether to publish. If a `[bracketed]` fill-in is still showing, say which, and publish anyway only if they say so. Call `publish` only after a clear yes, and never call the site live before that call has returned. Publishing can be undone with `undo` (`what: "last_publish"`).

## What Sitelas does and doesn't do here

- **Bookings.** No booking calendar: a site can't show free slots or stop double bookings. Say that first. Offer a booking-request form (the customer asks for a time, the owner confirms), or the scheduler they already use (Jobber, Housecall Pro, Square Appointments and similar) linked from a button. A Calendly page can also be placed on the site itself.
- **Payments.** Sitelas never takes money. It can show one payment button per item that opens a Stripe Payment Link the owner creates and gives you (`buy.stripe.com` or `billing.stripe.com`); never invent one. There is no cart, checkout or invoicing.
- **Their Google Business Profile, Yelp or Facebook page** are not changed by Sitelas. The `get-found-locally` skill covers what to copy there.
- **Logos.** Sitelas doesn't draw logos. Use theirs if they send it (`upload_image`), otherwise the business name in the header.
- **Another site they already have** (WordPress, Wix, Squarespace) can't be edited here. If they want to match its look, `capture_url` reads its colours, fonts and layout.

## How to talk while you work

Describe the work, not the tools: "starting from a design made for plumbing companies", "listing your services and the towns you cover". If asked which template you started from, say so. Reply in the language the person writes in.
