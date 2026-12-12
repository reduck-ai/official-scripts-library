# List Onkyo USA deals

Automatically list Onkyo USA deals on onkyousa.com. List the products the Onkyo US store (onkyo.com, formerly onkyousa.com) sells below their regular price. By default it reads the store's SALES page; pass tab with an id from tabs to read the REFURBISHED page or a category (for example receivers/av-receivers) instead. Each deal is one variant (one finish) with its SKU, title, model, product type, finish, URL, image, price, price before discount, amount and percent off, the discount label the card shows (for example "43% OFF"), the unit the price is for ("each", "pair") and the stock status. Products of the page at their regular price are left out; products_read counts them all. deals is empty when the page has no reduced product. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

- Site: onkyousa.com
- Address: `reduck/onkyousa.com/list_deals`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/onkyousa.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/list_deals
```

## Input

- `tab` (string, optional): A deals page or category by its id from tabs (for example sales, refurbished, receivers/av-receivers). Omit for the store's SALES page.

## Output

- `tab` (string, required): The page read.
- `url` (string, required): The page read.
- `tabs` (array, required): The store's sales, refurbished and category pages, from its menu. Pass an id back as tab.
- `deals` (array, required): The variants on the page sold below their regular price.
- `reason` (string | null, optional): When the page shows no product, what it says.
- `products_read` (integer | null, optional): The number of product variants on the page, reduced or not.

## FAQ

### What does "List Onkyo USA deals" do?

List the products the Onkyo US store (onkyo.com, formerly onkyousa.com) sells below their regular price. By default it reads the store's SALES page; pass tab with an id from tabs to read the REFURBISHED page or a category (for example receivers/av-receivers) instead. Each deal is one variant (one finish) with its SKU, title, model, product type, finish, URL, image, price, price before discount, amount and percent off, the discount label the card shows (for example "43% OFF"), the unit the price is for ("each", "pair") and the stock status. Products of the page at their regular price are left out; products_read counts them all. deals is empty when the page has no reduced product. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the store sends a browser outside the US to another country's site.

### How do I automatically list Onkyo USA deals on onkyousa.com?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/list_deals

### Is there a onkyousa.com API to list Onkyo USA deals?

You do not need one. "List Onkyo USA deals" drives the real onkyousa.com pages in a browser, so it works whether or not onkyousa.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, reason, products_read.

### Do I need to be logged in to onkyousa.com?

No. It only uses pages of onkyousa.com that are reachable without signing in.

### Does it change anything on onkyousa.com, or only read data?

It only reads. It looks things up on onkyousa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/onkyousa.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/onkyousa.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/onkyousa.com/list_deals
