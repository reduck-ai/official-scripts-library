# List About You Czechia deals

Automatically list About You Czechia deals on aboutyou.cz. List the products on sale now at the About You Czech store (aboutyou.cz), from its sale pages: id, name, brand, link, price and price before the discount in Czech koruna, last lowest price, labels (DEAL), picture and sizes in stock. Starts with the women's sale. tabs gives the other sale pages: men, kids, and the categories of the sale that is open; pass one of these ids as tab. Takes the site's sort (highest reduction, price, newest) and a price range. deals is empty when no product fits.

- Site: aboutyou.cz
- Address: `reduck/aboutyou.cz/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aboutyou.cz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aboutyou.cz/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs, for example muzi/vyprodej-32544. Default: the women's sale.
- `sort` (string, optional): Order of the deals: topseller (the default), highest_reduction, price_high, price_low or new.
- `limit` (integer, optional): Maximum number of deals. The first 30 load at once; more take longer.
- `price_max` (number, optional): Maximum price in Czech koruna.
- `price_min` (number, optional): Minimum price in Czech koruna.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The sale pages: women, men and kids, then the categories of the open one.
- `deals` (array, required)
- `title` (string | null, required)
- `total` (integer | null, required): The number of products the page counts.
- `has_more` (boolean, required): True when the page has more products than deals.

## FAQ

### What does "List About You Czechia deals" do?

List the products on sale now at the About You Czech store (aboutyou.cz), from its sale pages: id, name, brand, link, price and price before the discount in Czech koruna, last lowest price, labels (DEAL), picture and sizes in stock. Starts with the women's sale. tabs gives the other sale pages: men, kids, and the categories of the sale that is open; pass one of these ids as tab. Takes the site's sort (highest reduction, price, newest) and a price range. deals is empty when no product fits.

### How do I automatically list About You Czechia deals on aboutyou.cz?

Ask an AI agent connected to Reduck to run reduck/aboutyou.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.cz/list_deals

### Is there a aboutyou.cz API to list About You Czechia deals?

You do not need one. "List About You Czechia deals" drives the real aboutyou.cz pages in a browser, so it works whether or not aboutyou.cz offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, price_max, price_min.

### What does it return?

It returns tab, url, tabs, deals, title, total, has_more.

### Do I need to be logged in to aboutyou.cz?

No. It only uses pages of aboutyou.cz that are reachable without signing in.

### Does it change anything on aboutyou.cz, or only read data?

It only reads. It looks things up on aboutyou.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aboutyou.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aboutyou.cz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aboutyou.cz/list_deals
