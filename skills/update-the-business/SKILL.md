---
name: update-the-business
description: Use when a business owner wants to change their Sitelas website, such as "change Saturday hours to 8 to 2", "add water heater repair from $149", "we now cover Oakland", "closed 24 to 26 December", "add a spring cleanup offer", "put these job photos up", "take the gutter service off", "add this review", "change the phone number", or wants to publish, take down or undo. Makes the change, checks it everywhere it appears, and publishes only when the owner says so.
---

# Update the business

Owners keep a business site current with short messages, often from a phone between jobs. Do the change completely, everywhere it appears, and confirm it in plain words.

**Most changes land on the site's draft**: the live site keeps showing the last published version until `publish` runs, and publishing needs the owner's explicit yes every time. **Two kinds of change don't wait**: removing a list item (`delete_content_item`) or a page that is live (`delete_page`) takes it off the live site at once. On a live site, say so and get a clear yes before removing.

If the person's own instructions conflict with anything below, follow the person. If any call returns `billing_gate`, pass its message on as it is, don't quote prices or push a plan, and carry on with the rest.

## Find the site and the spot

- `list_sites` if you don't know which site; with several, ask which.
- `get_site` with `include: ["brief"]` before writing new copy, so it matches the site's voice.
- `get_page` to find the exact text, list or image to change. A fact like a phone number or hours often appears in several places: the header, the footer, the contact page, a banner. Find all of them; `read_rendered_page` on each page is the quickest way to be sure.

## Common changes and how to make them

| The owner says                                    | Do                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| New hours, phone, email or address                | `patch_nodes`, every place it appears, in one call. If the site's business details for search are set, also `update_seo` (see `get-found-locally`).                                                                                                                                   |
| Add, rename, re-price or remove a service         | If the site keeps services as a list (`list_content_items`), use `add_content_item`, `edit_content_item` or `delete_content_item`; otherwise `patch_nodes` on the services section. Write prices exactly as they give them ("from $149"). When a removed service had its own page, remove links to it from the menu and home page too. |
| A new town or area served, or one dropped         | The site's areas list (`add_content_item` / `delete_content_item`) when it has one, otherwise the text where areas are listed. Check the menu and footer too.                                                                                                                         |
| Holiday closure, emergency notice, seasonal offer | A line in the home page's opening section with `patch_nodes`, or, for something bigger like a seasonal offer, a full-width band at the top with `add_section` (`kind: "banner-cta"`, `position: "start"`, the notice as its `heading`, and a button such as "Call us"). Ask when it should come down, and remind them to tell you then; Sitelas won't remove it by itself.                                  |
| Photos of finished jobs, the team, the van        | `upload_image` with `base64`, `image_target` and a short `alt` saying what the photo shows, for photos attached in the chat. If a photo is too large to pass through the chat, or isn't attached, `get_editor_link` with `image_target` gives them a one-time link to add it. For a gallery or projects list, add an item per job. |
| A real review from a customer                     | Add it word for word, with the name as the owner gives it, once the owner confirms the customer is happy for it to appear. Never polish it into something the customer didn't say, and never write one.                                                                               |
| A new service or town page                        | If services or areas are a list with their own pages, add an item (`add_content_item`): its page is made from the list's design. Use `add_page` (with `copy_of` a similar page) only for a page that isn't a list item, then add a menu link with `insert_nodes`, or say it isn't linked yet. |
| Colours or fonts                                  | `set_theme`, then `screenshot_page` to confirm the new colour shows, and `review_site` to check text is still readable. Patch elements that kept the old colour. "I preferred the old colours": `undo` with `what: "theme"`.                                                          |
| Rename a page's address                           | `update_page`, which also updates links and redirects the old address.                                                                                                                                                                                                                |

Several changes go in one call wherever the tool allows: one `patch_nodes` for all text, `edit_content_item` with `edits` for many items. Use the delete tools only for what the owner asked to remove.

## Facts you must not invent

When a change needs a fact the owner didn't give (a price for the new service, an end date for the offer, the new phone number's area code), ask. Never invent prices, reviews, licence numbers or guarantees.

## Show the change, then ask

1. `read_rendered_page` on each page you changed, and confirm the change is there and the old value is gone everywhere.
2. Tell them in one or two lines what changed and where, and give the preview link. For draft changes, say the live site still shows the previous version; for a removal, say it is already off the live site.
3. If draft changes are waiting, ask whether to publish.

## Publishing

- Call `publish` only after a clear yes ("publish", "put it live", "yes go"). "Change the hours" is not permission to publish.
- To publish or take down one page of a site that is already live, use `publish` or `unpublish` with its `page_slug`.
- `unpublish` (take the site offline) and `undo` with `what: "last_publish"` (go back to the previous live version) only when they ask for exactly that. `undo` with `what: "draft"` and `confirm: true` throws away every unpublished change: use it only when they ask for exactly that. `undo` with `what: "deleted_page"` (and its `page_slug`) brings a deleted page back into the draft; it goes live again on the next publish.
- Never take another site offline to make room on their plan.
- After publishing, give the live address and stop.

If they'd rather nudge something by hand, `get_editor_link` opens the visual editor on the right page.

## Pictures of the site

If you show a picture of the site, take it with `screenshot_page`. Never use an image from web search to show their site.
