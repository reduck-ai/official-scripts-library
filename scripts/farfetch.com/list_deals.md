# List Farfetch deals

Automatically list Farfetch deals on farfetch.com. List the reduced products of Farfetch's sale on its French store (in French, prices in EUR), for one department (women, men or kids): the whole sale by default, or one sale page by its id from tabs (a category, last season). Returns one page of up to 96 deals, each with id, URL, name, brand and its id, price, list price, discount percent, images, label (such as Pre-Owned), condition, available sizes, stock quantity, and the card's delivery line on the cards the page draws first. Also returns the sale's heading, the sale pages the site links (tabs), the total count, has_next_page and the filters the site offers, with the ids that categories and colors take. Takes the site's sort and filters: price range, brands, categories, colors and discount range. deals is empty when the place has no reduced product today.

- Site: farfetch.com
- Address: `reduck/farfetch.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/farfetch.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/farfetch.com/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs. Default: the whole sale of the department.
- `page` (integer, optional): Result page, 96 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Default: the site's own order for the sale (newest in the sale first).
- `brands` (array, optional): Brand ids, from the brand_id of deals.
- `colors` (array, optional): Color ids, from the COLORS values of filters.
- `gender` (string, optional): The department of the sale.
- `discount` (string, optional): A discount range in percent, as min-max from the DISCOUNT_RANGES values of filters ("30-50").
- `price_max` (number, optional): Maximum price, in the store's currency (EUR).
- `price_min` (number, optional): Minimum price, in the store's currency (EUR).
- `categories` (array, optional): Category ids, from the CATEGORIES values of filters.

## Output

- `tab` (string, required): The id of the place read.
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The sale pages the site links for this department (all of the sale, each category, last season), each with the id that tab takes.
- `deals` (array, required): The products of the page in the site's order, up to 96. Empty when the place has no reduced product today.
- `gender` (string, required)
- `filters` (array, required): The filters the site offers for this page, with the ids that categories and colors take, and the ranges that discount and the prices take.
- `currency` (string | null, required): ISO 4217 code of every price of the page.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of products of the place, over all pages.
- `title` (string | null, optional): The heading of the sale page, in the page's words ("Promotions AH26 : jusqu'à -60 %").

## FAQ

### What does "List Farfetch deals" do?

List the reduced products of Farfetch's sale on its French store (in French, prices in EUR), for one department (women, men or kids): the whole sale by default, or one sale page by its id from tabs (a category, last season). Returns one page of up to 96 deals, each with id, URL, name, brand and its id, price, list price, discount percent, images, label (such as Pre-Owned), condition, available sizes, stock quantity, and the card's delivery line on the cards the page draws first. Also returns the sale's heading, the sale pages the site links (tabs), the total count, has_next_page and the filters the site offers, with the ids that categories and colors take. Takes the site's sort and filters: price range, brands, categories, colors and discount range. deals is empty when the place has no reduced product today.

### How do I automatically list Farfetch deals on farfetch.com?

Ask an AI agent connected to Reduck to run reduck/farfetch.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farfetch.com/list_deals

### Is there a farfetch.com API to list Farfetch deals?

You do not need one. "List Farfetch deals" drives the real farfetch.com pages in a browser, so it works whether or not farfetch.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, brands, colors, gender, discount, price_max, price_min, categories.

### What does it return?

It returns tab, url, page, tabs, deals, title, gender, filters, currency, has_next_page, total_results.

### Do I need to be logged in to farfetch.com?

No. It only uses pages of farfetch.com that are reachable without signing in.

### Does it change anything on farfetch.com, or only read data?

It only reads. It looks things up on farfetch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/farfetch.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farfetch.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/farfetch.com/list_deals
