# List Fat Brain Toys deals

Automatically list Fat Brain Toys deals on fatbraintoys.com. List the reduced products of the Fat Brain Toys (US) sale page (its SALE menu, "Toy Deals"), 50 a page, with its sort order and price range: each deal's SKU, URL, name, deal price, discount badge as the card writes it (for example "20% off!"), rating, review count and images. The card shows no price before the discount: get-product gives it. Returns the store's deals pages in tabs, total_results and has_next_page. When the sale has no product, deals is empty.

- Site: fatbraintoys.com
- Address: `reduck/fatbraintoys.com/list_deals`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fatbraintoys.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fatbraintoys.com/list_deals
```

## Input

- `tab` (string, optional): The deals page, by its id from tabs. The store has one: toy_deals.
- `page` (integer, optional): Result page, 50 deals a page.
- `sort` (string, optional): Sort order: popularity (default), price-asc, price-desc.
- `price_max` (number, optional): Maximum price in US dollars.
- `price_min` (number, optional): Minimum price in US dollars.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `title` (string | null, optional): The heading of the sale page, for example "Fat Brain Toys Cyber Week Deals".
- `total_results` (integer | null, optional)

## FAQ

### What does "List Fat Brain Toys deals" do?

List the reduced products of the Fat Brain Toys (US) sale page (its SALE menu, "Toy Deals"), 50 a page, with its sort order and price range: each deal's SKU, URL, name, deal price, discount badge as the card writes it (for example "20% off!"), rating, review count and images. The card shows no price before the discount: get-product gives it. Returns the store's deals pages in tabs, total_results and has_next_page. When the sale has no product, deals is empty.

### How do I automatically list Fat Brain Toys deals on fatbraintoys.com?

Ask an AI agent connected to Reduck to run reduck/fatbraintoys.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fatbraintoys.com/list_deals

### Is there a fatbraintoys.com API to list Fat Brain Toys deals?

You do not need one. "List Fat Brain Toys deals" drives the real fatbraintoys.com pages in a browser, so it works whether or not fatbraintoys.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, has_next_page, total_results.

### Do I need to be logged in to fatbraintoys.com?

No. It only uses pages of fatbraintoys.com that are reachable without signing in.

### Does it change anything on fatbraintoys.com, or only read data?

It only reads. It looks things up on fatbraintoys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fatbraintoys.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fatbraintoys.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fatbraintoys.com/list_deals
