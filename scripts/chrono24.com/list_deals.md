# List Chrono24 best deals

Automatically list Chrono24 best deals on chrono24.com. List the watches of Chrono24's Best Deals page (chrono24.com, prices for the United States), one page of 60 at a time. Chrono24 puts there the listings it finds cheaper than similar watches on its site: discount_label is that saving as the page shows it (-25%). It is not a cut in the seller's own price, so list_price is null unless the listing strikes a price through. Each deal gives its id, link, name, price, pictures, delivery line, shipping price and seller location. Optional: the site's sort orders (savings, price, newest, popularity), new or used, a price range, certified watches, brands and models, whose ids are in filters. Pass next_cursor back as cursor for the next page; it is null on the last one. tabs gives the deals pages of the site: pass an id as tab. country sets the delivery country, which changes prices and shipping. Deals is empty when no deal matches.

- Site: chrono24.com
- Address: `reduck/chrono24.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chrono24.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chrono24.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs.
- `sort` (string, optional): Sort order of the page. Default: relevance.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `country` (string, optional): Delivery country, as a code of the site's Shipping to list (FR). Default US.
- `brand_ids` (array, optional): Brands, by the number of a manufacturerIds value in filters (221 is Rolex).
- `certified` (boolean, optional): true keeps the watches that the site's Certified filter keeps.
- `condition` (string, optional): new (New/Unworn) or used. Default: both.
- `model_ids` (array, optional): Models, by the number of a models value in filters.
- `price_max` (integer, optional): Maximum price, in US dollars.
- `price_min` (integer, optional): Minimum price, in US dollars.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `message` (string | null, required): What the site says when nothing matches.
- `ships_to` (string | null, required): The delivery country selected on the site.
- `next_cursor` (integer | null, required)
- `sort` (string | null, optional)
- `filters` (array, optional): The quick filters offered for these deals.
- `heading` (string | null, optional)
- `total_text` (string | null, optional): The number of listings, in the page's words.

## FAQ

### What does "List Chrono24 best deals" do?

List the watches of Chrono24's Best Deals page (chrono24.com, prices for the United States), one page of 60 at a time. Chrono24 puts there the listings it finds cheaper than similar watches on its site: discount_label is that saving as the page shows it (-25%). It is not a cut in the seller's own price, so list_price is null unless the listing strikes a price through. Each deal gives its id, link, name, price, pictures, delivery line, shipping price and seller location. Optional: the site's sort orders (savings, price, newest, popularity), new or used, a price range, certified watches, brands and models, whose ids are in filters. Pass next_cursor back as cursor for the next page; it is null on the last one. tabs gives the deals pages of the site: pass an id as tab. country sets the delivery country, which changes prices and shipping. Deals is empty when no deal matches.

### How do I automatically list Chrono24 best deals on chrono24.com?

Ask an AI agent connected to Reduck to run reduck/chrono24.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chrono24.com/list_deals

### Is there a chrono24.com API to list Chrono24 best deals?

You do not need one. "List Chrono24 best deals" drives the real chrono24.com pages in a browser, so it works whether or not chrono24.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, country, brand_ids, certified, condition, model_ids, price_max, price_min.

### What does it return?

It returns tab, url, sort, tabs, deals, filters, heading, message, ships_to, total_text, next_cursor.

### Do I need to be logged in to chrono24.com?

No. It only uses pages of chrono24.com that are reachable without signing in.

### Does it change anything on chrono24.com, or only read data?

It only reads. It looks things up on chrono24.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chrono24.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chrono24.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chrono24.com/list_deals
