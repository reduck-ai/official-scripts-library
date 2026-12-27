# List Carrefour Belgium deals

Automatically list Carrefour Belgium deals on carrefour.be. List the products of Carrefour.be's (Belgium) "Toutes les promotions" page, 36 a page, in the site's order. tabs lists the sections the page offers: each kind of promotion (for example 1 + 1 Gratuit, Remise %) and each department (for example Boissons); pass an id back as tab to read that section only. Each deal has its product id (Get Carrefour Belgium product takes it), link, name, brand, price in euros and the struck-through price before the discount, unit price, how it is sold, the promotion label with its end date, badges, picture and availability. Many promotions do not lower the price of one item (1 + 1 gratuit, a discount from the second item): list_price is then null and deal_label says what the promotion is. An unknown tab is refused with the list of the sections online. Texts are in French.

- Site: carrefour.be
- Address: `reduck/carrefour.be/list_deals`
- Updated: 2026-12-26 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carrefour.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carrefour.be/list_deals
```

## Input

- `tab` (string, optional)
- `page` (integer, optional)

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Carrefour Belgium deals" do?

List the products of Carrefour.be's (Belgium) "Toutes les promotions" page, 36 a page, in the site's order. tabs lists the sections the page offers: each kind of promotion (for example 1 + 1 Gratuit, Remise %) and each department (for example Boissons); pass an id back as tab to read that section only. Each deal has its product id (Get Carrefour Belgium product takes it), link, name, brand, price in euros and the struck-through price before the discount, unit price, how it is sold, the promotion label with its end date, badges, picture and availability. Many promotions do not lower the price of one item (1 + 1 gratuit, a discount from the second item): list_price is then null and deal_label says what the promotion is. An unknown tab is refused with the list of the sections online. Texts are in French.

### How do I automatically list Carrefour Belgium deals on carrefour.be?

Ask an AI agent connected to Reduck to run reduck/carrefour.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.be/list_deals

### Is there a carrefour.be API to list Carrefour Belgium deals?

You do not need one. "List Carrefour Belgium deals" drives the real carrefour.be pages in a browser, so it works whether or not carrefour.be offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, tabs, deals, currency, has_next_page, total_results.

### Do I need to be logged in to carrefour.be?

No. It only uses pages of carrefour.be that are reachable without signing in.

### Does it change anything on carrefour.be, or only read data?

It only reads. It looks things up on carrefour.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carrefour.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carrefour.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carrefour.be/list_deals
