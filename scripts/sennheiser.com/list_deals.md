# List Sennheiser US deals

Automatically list Sennheiser US deals on sennheiser.com. List the products on sale in Sennheiser's US store (www.sennheiser.com, the pro audio store), with each product's name, page URL, article number, price and price before the discount in US dollars, the discount amount, stock and picture. By default it reads the special offers page the home page links to (for example "Holiday special offers"); pass a tab id from tabs to read a product category instead (headphones, microphones, wireless-systems...), where it keeps the products of the page that the store shows below their regular price. tabs lists the special offers page when the store has one, and the categories of the menu. When the special offers page is gone (no sale running), deals is empty and products_on_page is 0. A category page holds up to 24 products: total_count says how many the category has.

- Site: sennheiser.com
- Address: `reduck/sennheiser.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sennheiser.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/list_deals
```

## Input

- `tab` (string, optional): A place to read, by its id from tabs: special-offers (the default) or a category such as headphones or microphones.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required): The products of the page that the store sells below their regular price, in page order.
- `products_on_page` (integer, required): Products the page shows, on sale or not.
- `title` (string | null, optional)
- `total_count` (integer | null, optional): For a category tab; null for the special offers page.

## FAQ

### What does "List Sennheiser US deals" do?

List the products on sale in Sennheiser's US store (www.sennheiser.com, the pro audio store), with each product's name, page URL, article number, price and price before the discount in US dollars, the discount amount, stock and picture. By default it reads the special offers page the home page links to (for example "Holiday special offers"); pass a tab id from tabs to read a product category instead (headphones, microphones, wireless-systems...), where it keeps the products of the page that the store shows below their regular price. tabs lists the special offers page when the store has one, and the categories of the menu. When the special offers page is gone (no sale running), deals is empty and products_on_page is 0. A category page holds up to 24 products: total_count says how many the category has.

### How do I automatically list Sennheiser US deals on sennheiser.com?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/list_deals

### Is there a sennheiser.com API to list Sennheiser US deals?

You do not need one. "List Sennheiser US deals" drives the real sennheiser.com pages in a browser, so it works whether or not sennheiser.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title, total_count, products_on_page.

### Do I need to be logged in to sennheiser.com?

No. It only uses pages of sennheiser.com that are reachable without signing in.

### Does it change anything on sennheiser.com, or only read data?

It only reads. It looks things up on sennheiser.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sennheiser.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sennheiser.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sennheiser.com/list_deals
