# List T-Mobile deals

Automatically list T-Mobile deals on t-mobile.com. List the deals T-Mobile shows now on its deals pages (all deals, or a brand or event page such as Apple, Samsung, Black Friday, by its id from tabs), optionally one section of the page (phones, watches, tablets, accessories…, by its id from sections). Each deal is an offer card as the page shows it: section, brand, kicker and badge, headline, body text, legal line, call to action, product or offer URL and image. The deals pages show offers (On Us, $ off with a plan or trade-in), not product prices, so no price is returned. Returns the deals pages of the site's Deals menu in tabs and the sections of the page read.

- Site: t-mobile.com
- Address: `reduck/t-mobile.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/t-mobile.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs of an earlier call (for example apple-iphone-deals, samsung-phone-deals, black-friday-deals). Omit for the page of all deals (id all).
- `section` (string, optional): A section of the deals page, by its id from sections of an earlier call (for example phones, watches, tablets, accessories). Omit for every deal of the page.

## Output

- `tab` (string, required): Id of the deals page read (all for the page of all deals).
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages of the site's Deals menu; pass an id back as tab.
- `deals` (array, required): The offer cards of the page (or of the section), in page order.
- `sections` (array, required): The sections of the page read; pass an id back as section.
- `section` (string | null, optional): Id of the section read, or null for the whole page.

## FAQ

### What does "List T-Mobile deals" do?

List the deals T-Mobile shows now on its deals pages (all deals, or a brand or event page such as Apple, Samsung, Black Friday, by its id from tabs), optionally one section of the page (phones, watches, tablets, accessories…, by its id from sections). Each deal is an offer card as the page shows it: section, brand, kicker and badge, headline, body text, legal line, call to action, product or offer URL and image. The deals pages show offers (On Us, $ off with a plan or trade-in), not product prices, so no price is returned. Returns the deals pages of the site's Deals menu in tabs and the sections of the page read.

### How do I automatically list T-Mobile deals on t-mobile.com?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/list_deals

### Is there a t-mobile.com API to list T-Mobile deals?

You do not need one. "List T-Mobile deals" drives the real t-mobile.com pages in a browser, so it works whether or not t-mobile.com offers an API for this.

### What information do I need to provide?

Optional: tab, section.

### What does it return?

It returns tab, url, tabs, deals, section, sections.

### Do I need to be logged in to t-mobile.com?

No. It only uses pages of t-mobile.com that are reachable without signing in.

### Does it change anything on t-mobile.com, or only read data?

It only reads. It looks things up on t-mobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/t-mobile.com/list_deals
