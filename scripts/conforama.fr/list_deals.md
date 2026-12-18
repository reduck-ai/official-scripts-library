# List Conforama deals

Automatically list Conforama deals on conforama.fr. List the products on Conforama.fr's promotions pages (Nos Promotions, its sections such as Le Bon Plan, Exclu Web, Top Confo, Le moins cher, Offre de remboursement, and Ventes Privées), one page of results at a time: each product's id, name, link, image, price and struck-through price in euros, badges, rating, review count, the pickup and delivery lines of its card with the shipping price when the card gives a fixed one. Returns the deals sections the site offers, each with the id to pass back as tab; without tab it reads Nos Promotions. Pass page for further pages and stop when has_next_page is false. A section with no product today returns an empty list. Pass a product id or url to Get Conforama product.

- Site: conforama.fr
- Address: `reduck/conforama.fr/list_deals`
- Updated: 2026-12-17 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/conforama.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/conforama.fr/list_deals
```

## Input

- `tab` (string, optional): A deals section by its id from tabs, such as boutique-promotions/promotions-le-bon-plan. Omit for Nos Promotions.
- `page` (integer, optional): Result page, starting at 1.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): The currency of price, as a code: EUR.
- `has_next_page` (boolean, required)
- `title` (string | null, optional)
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Conforama deals" do?

List the products on Conforama.fr's promotions pages (Nos Promotions, its sections such as Le Bon Plan, Exclu Web, Top Confo, Le moins cher, Offre de remboursement, and Ventes Privées), one page of results at a time: each product's id, name, link, image, price and struck-through price in euros, badges, rating, review count, the pickup and delivery lines of its card with the shipping price when the card gives a fixed one. Returns the deals sections the site offers, each with the id to pass back as tab; without tab it reads Nos Promotions. Pass page for further pages and stop when has_next_page is false. A section with no product today returns an empty list. Pass a product id or url to Get Conforama product.

### How do I automatically list Conforama deals on conforama.fr?

Ask an AI agent connected to Reduck to run reduck/conforama.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conforama.fr/list_deals

### Is there a conforama.fr API to list Conforama deals?

You do not need one. "List Conforama deals" drives the real conforama.fr pages in a browser, so it works whether or not conforama.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to conforama.fr?

No. It only uses pages of conforama.fr that are reachable without signing in.

### Does it change anything on conforama.fr, or only read data?

It only reads. It looks things up on conforama.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/conforama.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conforama.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/conforama.fr/list_deals
