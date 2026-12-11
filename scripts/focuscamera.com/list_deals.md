# List Focus Camera deals

Automatically list Focus Camera deals on focuscamera.com. List the deals Focus Camera (focuscamera.com) shows now: its All Deals page by default, or another deals collection such as Canon Deals or Westcott Deals, 36 products per page in the site's order or a sort the site offers. Each product has its id, handle and link, title, brand, item number, price, the price range of a product with several variants, the struck-through price before the discount in US dollars, the card's badges (for example Best Seller, Trending) and image. The site shows in-stock products by default; the filters it applied are returned. Returns the collection title, the total count, the page count and next_page; it is null on the last page. A collection that does not exist is refused.

- Site: focuscamera.com
- Address: `reduck/focuscamera.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/focuscamera.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/list_deals
```

## Input

- `page` (integer, optional): Page of 36 products; pass next_page of the previous answer.
- `sort` (string, optional): A sort the page offers, as the site names it in its links: relevance (the default), price_min_to_max or price_max_to_min. Omit for the site's default order.
- `collection` (string, optional): The deals collection to read: its handle (all-deals, all-canon-deals, westcott-deals…) or its link, such as https://focuscamera.com/collections/all-deals. Defaults to the shop's All Deals page.

## Output

- `url` (string, required): The collection page read.
- `page` (integer, required)
- `items` (array, required)
- `collection` (string, required): The collection handle the site answered for.
- `sort` (string | null, optional): The sort the site applied.
- `title` (string | null, optional): The collection's title as the site gives it.
- `next_page` (integer | null, optional): Pass as page for the next products; null on the last page.
- `total_pages` (integer | null, optional)
- `total_results` (integer | null, optional): Products of the collection with the applied filters.
- `applied_filters` (array, optional): The filters the site applied, by their label (for example In Stock: True).

## FAQ

### What does "List Focus Camera deals" do?

List the deals Focus Camera (focuscamera.com) shows now: its All Deals page by default, or another deals collection such as Canon Deals or Westcott Deals, 36 products per page in the site's order or a sort the site offers. Each product has its id, handle and link, title, brand, item number, price, the price range of a product with several variants, the struck-through price before the discount in US dollars, the card's badges (for example Best Seller, Trending) and image. The site shows in-stock products by default; the filters it applied are returned. Returns the collection title, the total count, the page count and next_page; it is null on the last page. A collection that does not exist is refused.

### How do I automatically list Focus Camera deals on focuscamera.com?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/list_deals

### Is there a focuscamera.com API to list Focus Camera deals?

You do not need one. "List Focus Camera deals" drives the real focuscamera.com pages in a browser, so it works whether or not focuscamera.com offers an API for this.

### What information do I need to provide?

Optional: page, sort, collection.

### What does it return?

It returns url, page, sort, items, title, next_page, collection, total_pages, total_results, applied_filters.

### Do I need to be logged in to focuscamera.com?

No. It only uses pages of focuscamera.com that are reachable without signing in.

### Does it change anything on focuscamera.com, or only read data?

It only reads. It looks things up on focuscamera.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/focuscamera.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/focuscamera.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/focuscamera.com/list_deals
