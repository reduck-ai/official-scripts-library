# List notino.be deals

Automatically list notino.be deals on notino.be. List the products on Notino Belgium's promotions page (notino.be "Promotions Notino", French), one page of about 24 at a time: each deal's url and id (what Get notino.be product takes), brand, name, variant_name, price in EUR with its "de" prefix when it is the lowest of several sizes, labels (Promo, Cadeaux, Livraison gratuite...), sizes, rating and review_count, image. The page's cards show no price before the discount (list_price is null): Get notino.be product gives the "Prix minimal" that the product page shows. Returns the sections of the page in tabs (Cheveux, Corps, Maquillage, Parfums...): pass one id back as tab to read that section only. Pass page for the next page while has_next_page is true.

- Site: notino.be
- Address: `reduck/notino.be/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/notino.be/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/notino.be/list_deals
```

## Input

- `tab` (string, optional): A section of the promotions page, by its id from tabs. Omit for all promotions.
- `page` (integer, optional): Result page; has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)

## FAQ

### What does "List notino.be deals" do?

List the products on Notino Belgium's promotions page (notino.be "Promotions Notino", French), one page of about 24 at a time: each deal's url and id (what Get notino.be product takes), brand, name, variant_name, price in EUR with its "de" prefix when it is the lowest of several sizes, labels (Promo, Cadeaux, Livraison gratuite...), sizes, rating and review_count, image. The page's cards show no price before the discount (list_price is null): Get notino.be product gives the "Prix minimal" that the product page shows. Returns the sections of the page in tabs (Cheveux, Corps, Maquillage, Parfums...): pass one id back as tab to read that section only. Pass page for the next page while has_next_page is true.

### How do I automatically list notino.be deals on notino.be?

Ask an AI agent connected to Reduck to run reduck/notino.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notino.be/list_deals

### Is there a notino.be API to list notino.be deals?

You do not need one. "List notino.be deals" drives the real notino.be pages in a browser, so it works whether or not notino.be offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to notino.be?

No. It only uses pages of notino.be that are reachable without signing in.

### Does it change anything on notino.be, or only read data?

It only reads. It looks things up on notino.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/notino.be/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/notino.be/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/notino.be/list_deals
