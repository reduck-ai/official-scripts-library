# List Babolat deals

Automatically list Babolat deals on babolat.com. List the products that babolat.com, the shop of the racquet-sports brand Babolat, sells now below their regular price. The shop has no sale page and no sale filter, so the script reads a category of its menu and keeps the products that show a price struck through: each with its id and URL (for get-product), name, sport, price, price before the discount, discount badge, currency, pictures, colors, rating and review count. Without tab, it reads the Tennis category. tabs lists the main categories of the menu (Tennis / Shoes, Pickleball / Paddles…): pass an id as tab to read that category only. One run reads up to 5 pages of 24 products: next_cursor gives the next part of a longer category, and is null at its end. An empty list of deals means that nothing in the part read is reduced. The cards show no stock or delivery: those fields are null, and get-product gives them.

- Site: babolat.com
- Address: `reduck/babolat.com/list_deals`
- Updated: 2026-12-30 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/babolat.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/babolat.com/list_deals
```

## Input

- `tab` (string, optional): A category of the menu, by its id from tabs, for example B2C_NAVIGATION_TENNIS_SHOES. Default: the Tennis category.
- `cursor` (integer, optional): next_cursor of the previous run on the same tab; 0 for the first.
- `country` (string, optional): Code of the country whose store to read, among those of the shop's country picker: US (default), GB, FR, DE, ES, IT, NL, AT, PT, BE.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `products_read` (integer, optional): How many products of the category this run read, reduced or not.

## FAQ

### What does "List Babolat deals" do?

List the products that babolat.com, the shop of the racquet-sports brand Babolat, sells now below their regular price. The shop has no sale page and no sale filter, so the script reads a category of its menu and keeps the products that show a price struck through: each with its id and URL (for get-product), name, sport, price, price before the discount, discount badge, currency, pictures, colors, rating and review count. Without tab, it reads the Tennis category. tabs lists the main categories of the menu (Tennis / Shoes, Pickleball / Paddles…): pass an id as tab to read that category only. One run reads up to 5 pages of 24 products: next_cursor gives the next part of a longer category, and is null at its end. An empty list of deals means that nothing in the part read is reduced. The cards show no stock or delivery: those fields are null, and get-product gives them.

### How do I automatically list Babolat deals on babolat.com?

Ask an AI agent connected to Reduck to run reduck/babolat.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babolat.com/list_deals

### Is there a babolat.com API to list Babolat deals?

You do not need one. "List Babolat deals" drives the real babolat.com pages in a browser, so it works whether or not babolat.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, country.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, products_read.

### Do I need to be logged in to babolat.com?

No. It only uses pages of babolat.com that are reachable without signing in.

### Does it change anything on babolat.com, or only read data?

It only reads. It looks things up on babolat.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/babolat.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babolat.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/babolat.com/list_deals
