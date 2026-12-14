# List Cider deals

Automatically list Cider deals on shopcider.com. List the deals of the Cider store (shopcider.com): its Promo page, or another category page of the site, in the site's order, in the language and currency the site gives this browser. For each product: product id, name, link, colour, price now and price before the reduction, reduction label, the price with the first-order offer when the site shows one, tags, image, number of colours, rating, review count and sold-out state. The page shows about 10 products first and more as it scrolls: count sets how many to read, and complete says when the list reached its end. Also gives the total number of products of the page.

- Site: shopcider.com
- Address: `reduck/shopcider.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shopcider.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shopcider.com/list_deals
```

## Input

- `url` (string, optional): Link of a Cider category page, of the form https://www.shopcider.com/category/<name>-cid-<number>. Leave it out to read the Promo page (https://www.shopcider.com/category/promo-cid-1463).
- `count` (integer, optional): How many products to read, from the top of the page. The page loads about 20 more each time it scrolls.

## Output

- `url` (string, required)
- `items` (array, required)
- `title` (string | null, required): Title of the category page.
- `complete` (boolean, required): True when the list holds every product of the page; false when count stopped it first.
- `currency` (string | null, required): Currency of the prices, as an ISO code (EUR, USD).
- `totalResults` (integer | null, required): Number of products the page holds.

## FAQ

### What does "List Cider deals" do?

List the deals of the Cider store (shopcider.com): its Promo page, or another category page of the site, in the site's order, in the language and currency the site gives this browser. For each product: product id, name, link, colour, price now and price before the reduction, reduction label, the price with the first-order offer when the site shows one, tags, image, number of colours, rating, review count and sold-out state. The page shows about 10 products first and more as it scrolls: count sets how many to read, and complete says when the list reached its end. Also gives the total number of products of the page.

### How do I automatically list Cider deals on shopcider.com?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/list_deals

### Is there a shopcider.com API to list Cider deals?

You do not need one. "List Cider deals" drives the real shopcider.com pages in a browser, so it works whether or not shopcider.com offers an API for this.

### What information do I need to provide?

Optional: url, count.

### What does it return?

It returns url, items, title, complete, currency, totalResults.

### Do I need to be logged in to shopcider.com?

No. It only uses pages of shopcider.com that are reachable without signing in.

### Does it change anything on shopcider.com, or only read data?

It only reads. It looks things up on shopcider.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shopcider.com/list_deals
