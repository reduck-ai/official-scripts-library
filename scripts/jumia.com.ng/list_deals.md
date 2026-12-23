# List Jumia Nigeria deals

Automatically list Jumia Nigeria deals on jumia.com.ng. List the deals of Jumia Nigeria (jumia.com.ng), 40 at a time: by default its Flash Sales page, or another deals place by the id from tabs (a sale campaign such as Holiday Sale, when the site runs one). Optional: a category slug (phones-tablets, electronics, home-office, groceries…) and a page. Returns the tabs found (Flash Sales and each campaign whose badge the listed products show, with its name and id), the page's url, currency, has_next_page and deals: each product's sku, url, name, brand, deal price and price before discount in naira (NGN), discount badge, images, stock line, rating, rating count, Jumia Express, campaign badge, coupon and categories. A place with no deal today returns an empty list.

- Site: jumia.com.ng
- Address: `reduck/jumia.com.ng/list_deals`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jumia.com.ng/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jumia.com.ng/list_deals
```

## Input

- `tab` (string, optional): The id of a deals place, from tabs of an earlier run ("flash-sales", or "tag:<code>" for a sale campaign). Omit for Flash Sales.
- `page` (integer, optional): Page, 40 products a page.
- `category` (string, optional): A category slug from Jumia's links, for example phones-tablets, electronics, home-office, groceries.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string, optional)
- `url` (string, optional)
- `page` (integer, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "List Jumia Nigeria deals" do?

List the deals of Jumia Nigeria (jumia.com.ng), 40 at a time: by default its Flash Sales page, or another deals place by the id from tabs (a sale campaign such as Holiday Sale, when the site runs one). Optional: a category slug (phones-tablets, electronics, home-office, groceries…) and a page. Returns the tabs found (Flash Sales and each campaign whose badge the listed products show, with its name and id), the page's url, currency, has_next_page and deals: each product's sku, url, name, brand, deal price and price before discount in naira (NGN), discount badge, images, stock line, rating, rating count, Jumia Express, campaign badge, coupon and categories. A place with no deal today returns an empty list.

### How do I automatically list Jumia Nigeria deals on jumia.com.ng?

Ask an AI agent connected to Reduck to run reduck/jumia.com.ng/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jumia.com.ng/list_deals

### Is there a jumia.com.ng API to list Jumia Nigeria deals?

You do not need one. "List Jumia Nigeria deals" drives the real jumia.com.ng pages in a browser, so it works whether or not jumia.com.ng offers an API for this.

### What information do I need to provide?

Optional: tab, page, category.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to jumia.com.ng?

No. It only uses pages of jumia.com.ng that are reachable without signing in.

### Does it change anything on jumia.com.ng, or only read data?

It only reads. It looks things up on jumia.com.ng and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jumia.com.ng/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jumia.com.ng/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jumia.com.ng/list_deals
