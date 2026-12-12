# List Nothing US store deals

Automatically list Nothing US store deals on nothing.tech. List the products of the Nothing US store (us.nothing.tech) sold now below their regular price: the store has no deals page with products (its Offers page holds bundle and program offers only), so the script reads a category of the store, all products by default, and returns each colour or version whose price is below the price before discount the store gives, with product title, version, SKU, URL, image, price, price before discount and saving in US dollars, and stock. tabs lists the categories of the store menu, with the id to pass as tab. When nothing is reduced today, deals is empty and products_read says how many products were checked. A tab the store does not have fails with an error that lists the tabs.

- Site: nothing.tech
- Address: `reduck/nothing.tech/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/nothing.tech/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/nothing.tech/list_deals
```

## Input

- `tab` (string, optional): A category of the store by its id from tabs (e.g. phones, audio, watches, cmf). Default shop-all: every product.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `products_read` (integer, optional)
- `variants_read` (integer, optional)

## FAQ

### What does "List Nothing US store deals" do?

List the products of the Nothing US store (us.nothing.tech) sold now below their regular price: the store has no deals page with products (its Offers page holds bundle and program offers only), so the script reads a category of the store, all products by default, and returns each colour or version whose price is below the price before discount the store gives, with product title, version, SKU, URL, image, price, price before discount and saving in US dollars, and stock. tabs lists the categories of the store menu, with the id to pass as tab. When nothing is reduced today, deals is empty and products_read says how many products were checked. A tab the store does not have fails with an error that lists the tabs.

### How do I automatically list Nothing US store deals on nothing.tech?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/list_deals

### Is there a nothing.tech API to list Nothing US store deals?

You do not need one. "List Nothing US store deals" drives the real nothing.tech pages in a browser, so it works whether or not nothing.tech offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, products_read, variants_read.

### Do I need to be logged in to nothing.tech?

No. It only uses pages of nothing.tech that are reachable without signing in.

### Does it change anything on nothing.tech, or only read data?

It only reads. It looks things up on nothing.tech and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/nothing.tech/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/nothing.tech/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/nothing.tech/list_deals
