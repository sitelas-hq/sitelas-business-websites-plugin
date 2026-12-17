# Business Websites by Sitelas

![Sitelas](.claude-plugin/icon.png)

Build and run your business website from Claude. For plumbers, electricians, HVAC and
roofing companies, handymen, painters, landscapers, pest control and movers, and for auto
shops, spas, gyms, groomers, vets, clinics and small firms.

[Sitelas](https://sitelas.com) starts your site from a design made for your line of work,
fills in your services, the areas you cover, your phone number and a quote form, and
shows you a private preview. It goes live on your approval. After that you run it from
the same chat: read new quote requests and get replies drafted, change prices and hours,
add services and towns, and put it on your own domain.

This plugin works in Claude chat, Cowork and Claude Code.

## Install and connect

1. Add **Business Websites by Sitelas** from the plugins page in Claude (or `/plugin` in
   Claude Code).
2. On the plugin's page, connect **Sitelas** under Connectors and sign in to Sitelas
   (free to start; a custom domain needs a paid plan). Approve access in the browser
   window that opens.
3. Ask Claude, for example:

> Build a website for Rivera Plumbing in Austin, TX: emergency repairs, water heaters and drain cleaning, with a quote form.

> Any new quote requests this week? Draft replies to the real ones.

> Change our Saturday hours to 8 to 2 and add water heater repair from $149.

> Put the site on riveraplumbing.com.

## What's inside

**Connector.** `.mcp.json` points Claude at the Sitelas MCP server,
`https://sitelas.com/api/mcp`, the same server as the Sitelas listing in the Claude
connector directory. You sign in with OAuth; the plugin holds no keys or tokens.

**Skills.**

- `build-a-business-website`: checks for sites you already have, picks a design made for
  your trade or service, fills in your services, service areas, phone and quote form,
  removes the template's sample reviews and facts, checks every page, and shares a
  private preview before anything goes live.
- `answer-enquiries`: reads your site's quote requests and messages, puts urgent jobs and
  real quote requests first, pulls out the job details, and drafts replies and quotes for
  you to send yourself.
- `update-the-business`: hours, prices, services, areas, holiday notices, offers, job
  photos and real customer reviews, changed everywhere they appear on a private draft,
  and published only when you say so.
- `get-found-locally`: connects your own domain step by step, gives search engines your
  business type, phone and address, writes page titles for your service and town, and
  sets up Search Console, analytics and your sitemap.

## What it does and doesn't do

- The plugin runs no code on your machine: no hooks, no scripts, no local server.
  Everything Claude does goes to the Sitelas server under your own Sitelas account, and
  Sitelas handles it as its [privacy policy](https://sitelas.com/privacy) describes.
- Edits land on a private draft and go live when you tell Claude to publish. Removing a
  page or a list item, and site-wide search, analytics and domain settings, apply
  straight away.
- The skills tell Claude not to make up reviews, licence numbers, prices or contact
  details, and to tell you what it still needs from you instead.
- Sitelas doesn't send replies for you: they are drafted for you to send yourself.
- Sitelas has no booking calendar and takes no payments itself. A site can take booking
  requests, link to the scheduler you already use, and carry Stripe Payment Link buttons
  you create.
- Sitelas can't change your Google Business Profile or your domain's DNS. Claude tells
  you exactly what to change there.

## Support

- Documentation: https://sitelas.com/docs/agents
- Support: https://sitelas.com/docs/trust#support, or contact@sitelas.com
- Terms: https://sitelas.com/terms · Privacy: https://sitelas.com/privacy

## License

MIT. See [LICENSE](LICENSE).
