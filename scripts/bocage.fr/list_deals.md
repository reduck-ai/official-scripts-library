# List Bocage deals

Automatically list Bocage deals on bocage.fr. List the reduced products of bocage.fr (Bocage, France) from its sale pages ("Ventes privées", "Petits prix"), one page of 24 at a time. Without tab, reads the women's sale page; tabs lists every sale page and section the site's menu links to (women's, men's, by category, "Tout à -50%"), each with an id to pass back as tab. Each deal has its id, url, name, price, list_price (the struck-through price) and discount as the card shows them, its picture, colours and sizes with their stock. Prices are in euros. When the sale page holds no reduced product, deals is empty and message gives the site's words.

- Site: bocage.fr
- Address: `reduck/bocage.fr/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bocage.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bocage.fr/list_deals
```

## Input

- `tab` (string, optional): The sale page to read, as an id from tabs, e.g. "homme/petits-prix" or "femme/petits-prix/selection-50". Default: the women's sale page.
- `page` (integer, optional): Page of the sale page, 24 products a page. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `message` (string | null, required): The site's words when the page holds no product. Null otherwise.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)

## FAQ

### What does "List Bocage deals" do?

List the reduced products of bocage.fr (Bocage, France) from its sale pages ("Ventes privées", "Petits prix"), one page of 24 at a time. Without tab, reads the women's sale page; tabs lists every sale page and section the site's menu links to (women's, men's, by category, "Tout à -50%"), each with an id to pass back as tab. Each deal has its id, url, name, price, list_price (the struck-through price) and discount as the card shows them, its picture, colours and sizes with their stock. Prices are in euros. When the sale page holds no reduced product, deals is empty and message gives the site's words.

### How do I automatically list Bocage deals on bocage.fr?

Ask an AI agent connected to Reduck to run reduck/bocage.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bocage.fr/list_deals

### Is there a bocage.fr API to list Bocage deals?

You do not need one. "List Bocage deals" drives the real bocage.fr pages in a browser, so it works whether or not bocage.fr offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, title, message, currency, has_next_page.

### Do I need to be logged in to bocage.fr?

No. It only uses pages of bocage.fr that are reachable without signing in.

### Does it change anything on bocage.fr, or only read data?

It only reads. It looks things up on bocage.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bocage.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bocage.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bocage.fr/list_deals
