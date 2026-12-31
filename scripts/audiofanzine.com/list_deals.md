# List Audiofanzine price drops

Automatically list Audiofanzine price drops on audiofanzine.com. List the classified ads of Audiofanzine (fr.audiofanzine.com, France, used music gear) whose seller lowered the price, newest first, 30 a page: id, link, title, price in euros, struck-through price before the drop, the drop in the site's words, price with the site's buyer protection, condition, delivery line, seller with their rating, city, country and picture. tabs gives the categories of the page with the id to pass back as tab; without a tab, every category is read. Optional: words, a price range and a page. The offers of outside shops and promo codes that the site announces on its Promos page are not included. A page past the last one, or a category with no price drop, returns an empty list.

- Site: audiofanzine.com
- Address: `reduck/audiofanzine.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audiofanzine.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audiofanzine.com/list_deals
```

## Input

- `tab` (string, optional): A category id from tabs of an earlier answer, for example guitare. Omit for every category.
- `page` (integer, optional): Result page, 30 ads a page.
- `query` (string, optional): Only the price drops that match these words.
- `maxPrice` (number, optional): Highest price in euros.
- `minPrice` (number, optional): Lowest price in euros.

## Output

- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The categories the page offers, to pass back as tab.
- `deals` (array, required)
- `total` (integer | null, required): The number of ads the site counts; 0 on a page past the last one.
- `has_next_page` (boolean, required)
- `tab` (string | null, optional)

## FAQ

### What does "List Audiofanzine price drops" do?

List the classified ads of Audiofanzine (fr.audiofanzine.com, France, used music gear) whose seller lowered the price, newest first, 30 a page: id, link, title, price in euros, struck-through price before the drop, the drop in the site's words, price with the site's buyer protection, condition, delivery line, seller with their rating, city, country and picture. tabs gives the categories of the page with the id to pass back as tab; without a tab, every category is read. Optional: words, a price range and a page. The offers of outside shops and promo codes that the site announces on its Promos page are not included. A page past the last one, or a category with no price drop, returns an empty list.

### How do I automatically list Audiofanzine price drops on audiofanzine.com?

Ask an AI agent connected to Reduck to run reduck/audiofanzine.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audiofanzine.com/list_deals

### Is there a audiofanzine.com API to list Audiofanzine price drops?

You do not need one. "List Audiofanzine price drops" drives the real audiofanzine.com pages in a browser, so it works whether or not audiofanzine.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, query, maxPrice, minPrice.

### What does it return?

It returns tab, url, page, tabs, deals, total, has_next_page.

### Do I need to be logged in to audiofanzine.com?

No. It only uses pages of audiofanzine.com that are reachable without signing in.

### Does it change anything on audiofanzine.com, or only read data?

It only reads. It looks things up on audiofanzine.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audiofanzine.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audiofanzine.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audiofanzine.com/list_deals
