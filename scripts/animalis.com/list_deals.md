# List Animalis deals

Automatically list Animalis deals on animalis.com. List the products of a deals page of the Animalis pet store (animalis.com, France), 24 per page: each with its name, brand, URL and id for Get Animalis product, picture, price, price before the discount, promotion badges (for example "Destockage 30%" or "6+1 offert"), unit price, rating and review count. Returns the store's deals pages found in its menu (sales, promotions, clearance, multi-buy offers) in tabs; pass one's id as tab to read it. Without tab it reads the sales page, else the clearance page, else the promotions page. A product without a price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page.

- Site: animalis.com
- Address: `reduck/animalis.com/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/animalis.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/animalis.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example promotions-destockage). Omit for the default one.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total` (integer | null, optional)

## FAQ

### What does "List Animalis deals" do?

List the products of a deals page of the Animalis pet store (animalis.com, France), 24 per page: each with its name, brand, URL and id for Get Animalis product, picture, price, price before the discount, promotion badges (for example "Destockage 30%" or "6+1 offert"), unit price, rating and review count. Returns the store's deals pages found in its menu (sales, promotions, clearance, multi-buy offers) in tabs; pass one's id as tab to read it. Without tab it reads the sales page, else the clearance page, else the promotions page. A product without a price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page.

### How do I automatically list Animalis deals on animalis.com?

Ask an AI agent connected to Reduck to run reduck/animalis.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/animalis.com/list_deals

### Is there a animalis.com API to list Animalis deals?

You do not need one. "List Animalis deals" drives the real animalis.com pages in a browser, so it works whether or not animalis.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, next_cursor.

### Do I need to be logged in to animalis.com?

No. It only uses pages of animalis.com that are reachable without signing in.

### Does it change anything on animalis.com, or only read data?

It only reads. It looks things up on animalis.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/animalis.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/animalis.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/animalis.com/list_deals
