# List GEMO deals

Automatically list GEMO deals on gemo.fr. List the products of a deals page of GEMO (gemo.fr, French shoe and clothing store), 30 at a time: by default the first offer of its "Bonnes Affaires" page (today -30% on a selection of sports brands), or another offer by its id from tabs (for example derniere-chance, collection-de-noel). Each product has its GEMO reference, link, name, brand, price in euros and the struck-through price before the discount with the discount badge as the card writes it (for example "-30%"), colours, badges, rating, review count and picture. An offer such as "-50% on the second item" is taken off in the cart, so its products come with list_price null. Also returns the offers of the deals page (tabs) and the number of products of the list. Pass next_page back as page for the next 30; it is null on the last page, and a page past the last one returns an empty list. An unknown tab is refused with the list of the offers. Texts are in French.

- Site: gemo.fr
- Address: `reduck/gemo.fr/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gemo.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gemo.fr/list_deals
```

## Input

- `tab` (string, optional): The id of a deals page from tabs (for example bonnes-affaires-chaussures). Omit for the first offer of the deals page.
- `page` (integer, optional): The page of the product list, 30 products a page; next_page of the previous call.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The product list page read.
- `tabs` (array, required): The offers of the GEMO deals page now, in its order.
- `deals` (array, required)
- `next_page` (integer | null, required): Pass it as page for the next 30 products; null on the last page.
- `page` (integer, optional): The page read.
- `total` (integer | null, optional): The number of products the list states.

## FAQ

### What does "List GEMO deals" do?

List the products of a deals page of GEMO (gemo.fr, French shoe and clothing store), 30 at a time: by default the first offer of its "Bonnes Affaires" page (today -30% on a selection of sports brands), or another offer by its id from tabs (for example derniere-chance, collection-de-noel). Each product has its GEMO reference, link, name, brand, price in euros and the struck-through price before the discount with the discount badge as the card writes it (for example "-30%"), colours, badges, rating, review count and picture. An offer such as "-50% on the second item" is taken off in the cart, so its products come with list_price null. Also returns the offers of the deals page (tabs) and the number of products of the list. Pass next_page back as page for the next 30; it is null on the last page, and a page past the last one returns an empty list. An unknown tab is refused with the list of the offers. Texts are in French.

### How do I automatically list GEMO deals on gemo.fr?

Ask an AI agent connected to Reduck to run reduck/gemo.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gemo.fr/list_deals

### Is there a gemo.fr API to list GEMO deals?

You do not need one. "List GEMO deals" drives the real gemo.fr pages in a browser, so it works whether or not gemo.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, next_page.

### Do I need to be logged in to gemo.fr?

No. It only uses pages of gemo.fr that are reachable without signing in.

### Does it change anything on gemo.fr, or only read data?

It only reads. It looks things up on gemo.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gemo.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gemo.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gemo.fr/list_deals
