# List El Corte Inglés deals

Automatically list El Corte Inglés deals on elcorteingles.es. List the products of an El Corte Inglés Spain (elcorteingles.es) offers page, one page of about 12 at a time: each product's id for Get El Corte Inglés product, name, link, brand, picture, price and struck-through price in euros, discount and seller. The offers pages are the ones the site's menu links to today (for example its seasonal electronics offers, sports discounts, the offers of the month), returned in tabs with their id and title; pass an id as tab to read that page, or omit it for the first one. Optional: page, sort order, and filters taken from facets. A product of an offers page that shows no struck-through price has list_price null. The offers pages change with the site's campaigns: when the menu links to none, deals and tabs are empty. Texts are in Spanish. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: elcorteingles.es
- Address: `reduck/elcorteingles.es/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/elcorteingles.es/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/elcorteingles.es/list_deals
```

## Input

- `tab` (string, optional): An offers page, by its id from tabs (for example descuentos/deportes). Omit for the first offers page of the site's menu.
- `page` (integer, optional): Result page; page_count says how many there are.
- `sort` (string, optional): Sort order: featuredDesc (the page's default), priceAsc, priceDesc, bestSellerQtyDesc, newInAsc, stockDesc, nameAsc, nameDesc, discountPerDesc (largest discount), ratingDesc.
- `filters` (array, optional): Filters, each as the filter value of facets in an earlier result for the same tab, for example brand::Nike.

## Output

- `tab` (string | null, required): The id of the offers page read; null when the menu links to none.
- `url` (string, required)
- `page` (integer | null, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required)
- `facets` (array, required)
- `currency` (string, required): The currency of every price: EUR.
- `page_count` (integer | null, required)

## FAQ

### What does "List El Corte Inglés deals" do?

List the products of an El Corte Inglés Spain (elcorteingles.es) offers page, one page of about 12 at a time: each product's id for Get El Corte Inglés product, name, link, brand, picture, price and struck-through price in euros, discount and seller. The offers pages are the ones the site's menu links to today (for example its seasonal electronics offers, sports discounts, the offers of the month), returned in tabs with their id and title; pass an id as tab to read that page, or omit it for the first one. Optional: page, sort order, and filters taken from facets. A product of an offers page that shows no struck-through price has list_price null. The offers pages change with the site's campaigns: when the menu links to none, deals and tabs are empty. Texts are in Spanish. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list El Corte Inglés deals on elcorteingles.es?

Ask an AI agent connected to Reduck to run reduck/elcorteingles.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elcorteingles.es/list_deals

### Is there a elcorteingles.es API to list El Corte Inglés deals?

You do not need one. "List El Corte Inglés deals" drives the real elcorteingles.es pages in a browser, so it works whether or not elcorteingles.es offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, filters.

### What does it return?

It returns tab, url, page, tabs, deals, total, facets, currency, page_count.

### Do I need to be logged in to elcorteingles.es?

No. It only uses pages of elcorteingles.es that are reachable without signing in.

### Does it change anything on elcorteingles.es, or only read data?

It only reads. It looks things up on elcorteingles.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/elcorteingles.es/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/elcorteingles.es/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/elcorteingles.es/list_deals
