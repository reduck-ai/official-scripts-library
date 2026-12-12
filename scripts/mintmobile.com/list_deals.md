# List Mint Mobile device deals

Automatically list Mint Mobile device deals on mintmobile.com. List the devices that mintmobile.com's shop sells now below their regular price, from one of its device listings (the "Phone Deals" page of all phones by default, a phone brand, or smartwatches): each device's id, name, brand, URL, image, price and price before the reduction as the card shows them, the monthly price line, the card's badge (for example "Limited Time Offer"), the site's offer text (for example "LIMITED TIME OFFER - $170 off Moto G Play (2026)"), the amount off, and whether a variant is in stock. A listing with no reduced device today returns deals empty. Also returns the listings in tabs (pass an id back as tab) and the deals pages the site links to in deal_pages. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the site stops serving its listing scripts to other browsers after a few loads.

- Site: mintmobile.com
- Address: `reduck/mintmobile.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mintmobile.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/list_deals
```

## Input

- `tab` (string, optional): A device listing by its id from tabs: cell-phones (all phones, the shop's Phone Deals page), apple, samsung, google, smartwatches. Omit for cell-phones.

## Output

- `tab` (string, required): The listing read.
- `url` (string, required): The listing page read.
- `tabs` (array, required)
- `deals` (array, required): The devices of the listing whose card shows a price before a reduction, in the listing's order.
- `deal_pages` (array, required): The deals pages the listing links to (the shop's promotions page, brand deals pages).

## FAQ

### What does "List Mint Mobile device deals" do?

List the devices that mintmobile.com's shop sells now below their regular price, from one of its device listings (the "Phone Deals" page of all phones by default, a phone brand, or smartwatches): each device's id, name, brand, URL, image, price and price before the reduction as the card shows them, the monthly price line, the card's badge (for example "Limited Time Offer"), the site's offer text (for example "LIMITED TIME OFFER - $170 off Moto G Play (2026)"), the amount off, and whether a variant is in stock. A listing with no reduced device today returns deals empty. Also returns the listings in tabs (pass an id back as tab) and the deals pages the site links to in deal_pages. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the site stops serving its listing scripts to other browsers after a few loads.

### How do I automatically list Mint Mobile device deals on mintmobile.com?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/list_deals

### Is there a mintmobile.com API to list Mint Mobile device deals?

You do not need one. "List Mint Mobile device deals" drives the real mintmobile.com pages in a browser, so it works whether or not mintmobile.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, deal_pages.

### Do I need to be logged in to mintmobile.com?

No. It only uses pages of mintmobile.com that are reachable without signing in.

### Does it change anything on mintmobile.com, or only read data?

It only reads. It looks things up on mintmobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mintmobile.com/list_deals
