# Get a dealnews deal

Automatically get a dealnews deal on dealnews.com. Reads one deal of dealnews (dealnews.com) from its id (from list_deals or search-products) or its dealnews page URL: the deal card (title, store, price line, price and price before, shipping, badges, verified time, link), the product it is about when dealnews names one (name, brand, description, picture, and the price of each store dealnews tracks, with stock and end date), its features, the creators' picks, its details (published, popularity), tags and the related deals of the page. A store-wide sale has no product: its product fields are null. Callers must run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers.

- Site: dealnews.com
- Address: `reduck/dealnews.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dealnews.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dealnews.com/get-product
```

## Input

- `id` (string, optional): The deal id from list_deals or search-products. Give id or url.
- `url` (string, optional): A dealnews page of the deal, https://www.dealnews.com/.../<id>.html or a /products/... page.

## Output

- `url` (string, required): The dealnews page read.
- `deal` (object, required): The deal card.
- `product` (object, required): The product the deal is about, as the page's schema.org data gives it; null fields for a store-wide sale.
- `tags` (array, optional): The tags of the deal.
- `picks` (array, optional): Why dealnews creators picked it.
- `details` (array, optional): The details lines as written (published, verified, popularity).
- `related` (array, optional): The other deals of the page, in the shape of list_deals.
- `features` (array, optional): The bullet points of the deal.

## FAQ

### What does "Get a dealnews deal" do?

Reads one deal of dealnews (dealnews.com) from its id (from list_deals or search-products) or its dealnews page URL: the deal card (title, store, price line, price and price before, shipping, badges, verified time, link), the product it is about when dealnews names one (name, brand, description, picture, and the price of each store dealnews tracks, with stock and end date), its features, the creators' picks, its details (published, popularity), tags and the related deals of the page. A store-wide sale has no product: its product fields are null. Callers must run it on a managed browser with a US proxy (browser: "cloud", country: "US"), because the site blocks other browsers.

### How do I automatically get a dealnews deal on dealnews.com?

Ask an AI agent connected to Reduck to run reduck/dealnews.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealnews.com/get-product

### Is there a dealnews.com API to get a dealnews deal?

You do not need one. "Get a dealnews deal" drives the real dealnews.com pages in a browser, so it works whether or not dealnews.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns url, deal, tags, picks, details, product, related, features.

### Do I need to be logged in to dealnews.com?

No. It only uses pages of dealnews.com that are reachable without signing in.

### Does it change anything on dealnews.com, or only read data?

It only reads. It looks things up on dealnews.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dealnews.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealnews.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dealnews.com/get-product
