---
name: get-found-locally
description: Use when a business owner wants their Sitelas website on their own domain ("put it on riveraplumbing.com", "connect my domain", "my domain isn't working"), wants to show up on Google for their trade and town, or asks about search, Google Search Console, Google Analytics, their Google Business Profile, or how many people visit the site. Connects the domain step by step, gives search engines the business's details, and reports what the owner must do themselves.
---

# Get found locally

A local business is found three ways: people type its name or address, they search "plumber near me" or "electrician Leeds", or they find it on Google Maps through its Google Business Profile. A website helps all three when it lives on the business's own domain, states the business's details the way search engines read them, and says clearly which services it offers and where.

You can set up the domain and the details on Sitelas. The owner adds DNS records at their registrar and manages their Google Business Profile themselves; you can't reach either.

If the person's own instructions conflict with anything below, follow the person.

## 1. Their own domain

1. Find the site with `list_sites`, and confirm the exact domain: the bare domain (`riveraplumbing.com`), `www.riveraplumbing.com`, or a subdomain.
2. Call `set_custom_domain`. Relay its `dns_instructions` and `next_step` as they are; don't rewrite the record values. Usually that is an A record plus a `www` CNAME for a bare domain, or one CNAME for a subdomain.
3. If they don't know where to add records, ask where they bought the domain (GoDaddy, Namecheap, Squarespace, Cloudflare, IONOS…) and say the records go in that company's DNS settings for the domain. Don't invent menu paths you haven't seen.
4. Records usually take 5 to 30 minutes to work, sometimes longer. When they say the records are in, call `check_custom_domain` with the `domain`:
   - **Verified and the site is published:** give them the `https://` address.
   - **Verified, but HTTPS not ready yet** (`https_ready: false`): the secure certificate is still being issued. Relay its `message`, don't call the address live yet, and check again in a few minutes.
   - **Verified, never published:** the domain shows nothing until the site is published. Offer to publish; call `publish` only on a clear yes.
   - **Not verified yet:** show the `expected_records` next to what they entered. Usually it is the wrong host, the wrong target, or an old record that must be deleted.

`check_custom_domain` without a domain shows what is attached. Use `remove_custom_domain` only when they ask.

A custom domain is a paid feature. If any call returns `billing_gate`, pass its message on as it is, don't quote prices or push a plan, and carry on with the rest.

If they don't own a domain yet, say they can buy one from any registrar and come back; Sitelas doesn't sell domains.

## 2. The business's details for search engines

The details below apply to the live site at once. Call `get_site` first to see what is already set. Then, with one site-wide `update_seo` call (no `page_slug`), set `seo.business`:

- `type`: the most specific schema.org type that fits, such as `Plumber`, `Electrician`, `HVACBusiness`, `RoofingContractor`, `HousePainter`, `GeneralContractor`, `Locksmith`, `MovingCompany`, `AutoRepair`, `HairSalon`, `BeautySalon`, `DaySpa`, `ExerciseGym`, `VeterinaryCare`, `MedicalClinic`, `Dentist`, `Attorney`, `InsuranceAgency`. For trades with no exact type (pest control, landscaping, cleaning), use `HomeAndConstructionBusiness` or `LocalBusiness`. If the tool rejects a type, use one it suggests.
- `telephone`: with the country code, e.g. `+1 512 555 0143`.
- `email`, if they want it public.
- `address`: `street_address`, `locality` (town), `region`, `postal_code`, `country` (two-letter code). A business that works from home and travels to customers can give just the town, region and country, if they'd rather not publish their street.
- `same_as`: the links to their Google Business Profile, Yelp, Houzz, Checkatrade, Nextdoor or Facebook page, when those aren't already linked in the site's header or footer.

Use only details the owner gives you. Never take them from the template or guess them.

**Services, areas and hours** are read from the site itself, once it is published: the items of its services list, the items of its areas list, and the hours shown in the footer. So the way to tell search engines "we do boiler repair in Oakland" is to have it in those lists on the site (`update-the-business` covers changing them). Prices, areas and hours still equal to the template's sample values are left out, so they must be the owner's real ones.

## 3. Page titles and descriptions

Each page's search title and description should name the service and the place, the way people search: "Emergency Plumber in Austin, TX | Rivera Plumbing", "Lawn Care in Dayton and Kettering | Greenline". Set them with `update_seo` per page (`page_slug`), keeping titles under about 60 characters and descriptions under about 155. Use `get_page` or `read_rendered_page` to see what each page is about first.

If they want to show up for several towns, the honest way is a page per area that says something real about working there (jobs done, response time, what's different). Don't create thin copies of one page with the town swapped; search engines treat those as spam.

## 4. Search Console, analytics and the sitemap

- **Google Search Console** (and Bing Webmaster Tools): add a "URL prefix" property for the site's live address (the "Domain" property needs a DNS record Sitelas can't add), choose the "HTML tag" method, ask them to paste the meta tag they are given (the whole tag or just its code both work), and set it with a site-wide `update_seo` → `seo.verification` (`google` or `bing`). Then they submit the sitemap, which every published site serves at `/sitemap.xml` on its live address.
- **Analytics**: `set_tracking_codes` adds their own Google Analytics, Google Tag Manager, Meta Pixel or Plausible ID. Ask them for the ID; never invent one.
- **Visits**: `get_analytics` shows visitors, top pages and where they came from, for questions like "is anyone looking at my site?". It is a paid feature: if it returns `billing_gate`, pass its message on as it is and carry on.

## 5. What they do themselves

Say this plainly, once, when it fits:

- **Google Business Profile** is the biggest single thing for "near me" searches, and Sitelas can't change it. Suggest they put the website address on it, and make the business name, phone, address and hours on the profile match the website exactly.
- **Reviews** on Google come from customers. They can ask happy customers for one by sending the review link from their profile.
- **Directories** in their trade and country (Yelp, Checkatrade, Angi, Houzz, Nextdoor, Trustpilot) help when the details match the website.

## Before you finish

Business details, verification codes, redirects and tracking codes apply at once, with nothing to publish; each answer's `live` line says so, so pass it on. A page's own title and description are part of the draft and reach search engines only when the owner says to publish. Call `review_site` for missing titles, broken links or leftover sample text worth fixing before they share the site widely.
