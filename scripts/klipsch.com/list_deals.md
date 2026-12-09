# List Klipsch deals

Automatically list Klipsch deals on klipsch.com. List the products on Klipsch.com's US deals pages: Specials (Sales) by default, or another deals tab by its id from tabs (specials/outlet for the Outlet, refurbished for Certified Refurbished). Returns every card of the page: its SKU, title, URL, image, price and price before the discount as numbers in USD with the page's text, the unit the price is for (Each, Per Pair), the discount badge (for example "53% Off") or another card label (for example "Certified Refurbished"), finishes and the stock line when the card shows one. Rating and review count are given when the site's Bazaarvoice widget has drawn them on the card, else null; get-product gives them for one product. Returns the deals tabs found on the site. Refurbished items show no price before a discount, so their list_price is null. Run it on a managed browser with a US proxy (browser cloud, country US): Klipsch sends other countries to a local site without a shop.

- Site: klipsch.com
- Address: `reduck/klipsch.com/list_deals`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/klipsch.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/klipsch.com/list_deals
```

## Input

- `tab` (string, optional): A deals tab by its id from tabs of an earlier call: specials (Sales, the default), specials/outlet (Outlet) or refurbished (Certified Refurbished).

## Output

- `tab` (string, required): The id of the tab read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages found on the site; pass an id back as tab.
- `deals` (array, required): Every product card of the page, in the page's order.

## FAQ

### What does "List Klipsch deals" do?

List the products on Klipsch.com's US deals pages: Specials (Sales) by default, or another deals tab by its id from tabs (specials/outlet for the Outlet, refurbished for Certified Refurbished). Returns every card of the page: its SKU, title, URL, image, price and price before the discount as numbers in USD with the page's text, the unit the price is for (Each, Per Pair), the discount badge (for example "53% Off") or another card label (for example "Certified Refurbished"), finishes and the stock line when the card shows one. Rating and review count are given when the site's Bazaarvoice widget has drawn them on the card, else null; get-product gives them for one product. Returns the deals tabs found on the site. Refurbished items show no price before a discount, so their list_price is null. Run it on a managed browser with a US proxy (browser cloud, country US): Klipsch sends other countries to a local site without a shop.

### How do I automatically list Klipsch deals on klipsch.com?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/list_deals

### Is there a klipsch.com API to list Klipsch deals?

You do not need one. "List Klipsch deals" drives the real klipsch.com pages in a browser, so it works whether or not klipsch.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to klipsch.com?

No. It only uses pages of klipsch.com that are reachable without signing in.

### Does it change anything on klipsch.com, or only read data?

It only reads. It looks things up on klipsch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/klipsch.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/klipsch.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/klipsch.com/list_deals
