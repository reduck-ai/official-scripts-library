# List Aigle deals

Automatically list Aigle deals on aigle.com. List the products that aigle.com sells below their regular price in France, one page of the shop (40 products) at a time: each product colour's id, link, name, price, price before the discount, discount, badges, pictures and other colours. Without tab, it reads the promotion of the moment in the shop's menu (sales, privilege days), or the shop's first category when the menu has none. tabs gives the places to read, by their id: the pages of the promotion, by category and by discount, then the main categories, which last all year. A page also holds products at their regular price, which are left out, so a page can give fewer than 40 deals, or none, while others follow. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last one. total counts all the products of the place. refinements gives the filters of the place, taken back as id:value. site_messages are the offers at the top of the site.

- Site: aigle.com
- Address: `reduck/aigle.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aigle.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aigle.com/list_deals
```

## Input

- `tab` (string, optional): The place to read, by its id from tabs ("homme"). Omit for the promotion of the moment.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `maxPrice` (number, optional): Highest price, in euros. The shop compares it with the price before the discount.
- `minPrice` (number, optional): Lowest price, in euros. The shop compares it with the price before the discount.
- `refinements` (array, optional): Filters as id:value, taken from refinements of an earlier call for the same tab ("akeneo_gender:F"). Values of one filter are alternatives; different filters all apply.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `refinements` (array, required)
- `site_messages` (array, required): The offers and delivery lines at the top of the site. They are for the whole basket.
- `title` (string | null, optional)
- `total` (integer | null, optional): The products the place counts.

## FAQ

### What does "List Aigle deals" do?

List the products that aigle.com sells below their regular price in France, one page of the shop (40 products) at a time: each product colour's id, link, name, price, price before the discount, discount, badges, pictures and other colours. Without tab, it reads the promotion of the moment in the shop's menu (sales, privilege days), or the shop's first category when the menu has none. tabs gives the places to read, by their id: the pages of the promotion, by category and by discount, then the main categories, which last all year. A page also holds products at their regular price, which are left out, so a page can give fewer than 40 deals, or none, while others follow. Pass next_cursor back as cursor, with the same tab, for the next page; it is null on the last one. total counts all the products of the place. refinements gives the filters of the place, taken back as id:value. site_messages are the offers at the top of the site.

### How do I automatically list Aigle deals on aigle.com?

Ask an AI agent connected to Reduck to run reduck/aigle.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aigle.com/list_deals

### Is there a aigle.com API to list Aigle deals?

You do not need one. "List Aigle deals" drives the real aigle.com pages in a browser, so it works whether or not aigle.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, maxPrice, minPrice, refinements.

### What does it return?

It returns tab, url, tabs, deals, title, total, next_cursor, refinements, site_messages.

### Do I need to be logged in to aigle.com?

No. It only uses pages of aigle.com that are reachable without signing in.

### Does it change anything on aigle.com, or only read data?

It only reads. It looks things up on aigle.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aigle.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aigle.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aigle.com/list_deals
