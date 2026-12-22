# List FACES deals

Automatically list FACES deals on faces.com. List the reduced products of the FACES beauty store (faces.com, which serves the UAE store faces.ae, prices in AED) from its Offers page, 24 a page: each product's name, brand, type, size, price (the "from" price when it has several sizes), struck-through price when the card shows one, discount badge (such as 30% OFF), other badges, rating, review count and pictures. Returns the sections of the Offers page (Special Offers, Exclusive Bundles) in tabs: pass one's id as tab to read that section only. Without tab, it reads the whole Offers page. Pass next_page back as page for the next page; it is null on the last.

- Site: faces.com
- Address: `reduck/faces.com/list_deals`
- Updated: 2026-12-18 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/faces.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/faces.com/list_deals
```

## Input

- `tab` (string, optional): A section of the Offers page, by its id from tabs (for example beauty-offers or exclusive-bundles). Omit for the whole Offers page.
- `page` (integer, optional): Result page, 48 products a page, as the store's Load More gives them; next_page gives the next one.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `next_page` (integer | null, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List FACES deals" do?

List the reduced products of the FACES beauty store (faces.com, which serves the UAE store faces.ae, prices in AED) from its Offers page, 24 a page: each product's name, brand, type, size, price (the "from" price when it has several sizes), struck-through price when the card shows one, discount badge (such as 30% OFF), other badges, rating, review count and pictures. Returns the sections of the Offers page (Special Offers, Exclusive Bundles) in tabs: pass one's id as tab to read that section only. Without tab, it reads the whole Offers page. Pass next_page back as page for the next page; it is null on the last.

### How do I automatically list FACES deals on faces.com?

Ask an AI agent connected to Reduck to run reduck/faces.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/faces.com/list_deals

### Is there a faces.com API to list FACES deals?

You do not need one. "List FACES deals" drives the real faces.com pages in a browser, so it works whether or not faces.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, next_page, total_results.

### Do I need to be logged in to faces.com?

No. It only uses pages of faces.com that are reachable without signing in.

### Does it change anything on faces.com, or only read data?

It only reads. It looks things up on faces.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/faces.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/faces.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/faces.com/list_deals
