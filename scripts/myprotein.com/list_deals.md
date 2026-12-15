# List Myprotein deals

Automatically list Myprotein deals on myprotein.com. List the reduced products of Myprotein UK (myprotein.com). By default it reads the Clearance page of the site's menu (Protein Clearance & Sports Nutrition Sale, a multibuy): each item's SKU, name, price and was price in GBP, the discount as the page writes it ("24% Off"), picture and stock. Pass a tab id from tabs to read another offers page of the site (trending-products, all-offers): there each product card gives its id, URL, price, was price, saving, discount flag, rating, review count and variants. A card without a was price is not reduced. Returns the offers pages found on the site in tabs. Built and tested through a United Kingdom address.

- Site: myprotein.com
- Address: `reduck/myprotein.com/list_deals`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/myprotein.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/myprotein.com/list_deals
```

## Input

- `tab` (string, optional): An offers page, by its id from tabs (for example clearance-multibuy, trending-products, all-offers). Omit for the clearance page.
- `page` (integer, optional): Result page of a listing tab.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `page` (integer, optional)
- `title` (string | null, optional)

## FAQ

### What does "List Myprotein deals" do?

List the reduced products of Myprotein UK (myprotein.com). By default it reads the Clearance page of the site's menu (Protein Clearance & Sports Nutrition Sale, a multibuy): each item's SKU, name, price and was price in GBP, the discount as the page writes it ("24% Off"), picture and stock. Pass a tab id from tabs to read another offers page of the site (trending-products, all-offers): there each product card gives its id, URL, price, was price, saving, discount flag, rating, review count and variants. A card without a was price is not reduced. Returns the offers pages found on the site in tabs. Built and tested through a United Kingdom address.

### How do I automatically list Myprotein deals on myprotein.com?

Ask an AI agent connected to Reduck to run reduck/myprotein.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/myprotein.com/list_deals

### Is there a myprotein.com API to list Myprotein deals?

You do not need one. "List Myprotein deals" drives the real myprotein.com pages in a browser, so it works whether or not myprotein.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency.

### Do I need to be logged in to myprotein.com?

No. It only uses pages of myprotein.com that are reachable without signing in.

### Does it change anything on myprotein.com, or only read data?

It only reads. It looks things up on myprotein.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/myprotein.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/myprotein.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/myprotein.com/list_deals
