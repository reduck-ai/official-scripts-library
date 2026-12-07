# Get idealo.fr deals

Automatically get idealo.fr deals on idealo.fr. Get the deals page of idealo.fr: products with a price lower than usual, 60 a page, with the saving in percent.

- Site: idealo.fr
- Address: `reduck/idealo.fr/get-deals`
- Updated: 2026-12-05 (v2)
- Author: Reduck AI (reduck)

## About

Use it to find price drops on the French price comparison site. You can filter by category, product type, maker, minimum saving, rating and price range, and choose the sort order. Sponsored results come first and are marked. Each deal has the lowest price, the number of offers and a product id for the get-product script. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/idealo.fr/get-deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/idealo.fr/get-deals
```

## Input

- `page` (integer, optional): Result page, 60 deals a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as the site offers it: relevance (the site's default), lowest price first, highest price first, biggest saving first, newest first.
- `filters` (array, optional): Filter ids from the filter_groups of an earlier answer in the same category (product type, maker). Needs category_id. Values of one group are alternatives; values of different groups all apply.
- `price_max` (number | null, optional): Highest price, in the site's currency. Null for no upper limit.
- `price_min` (number | null, optional): Lowest price, in the site's currency. Null for no lower limit.
- `category_id` (string | null, optional): Only the deals of this category, by an id from the categories of an earlier answer. Null for every category.
- `short_term_deals` (boolean, optional): Only short-term deals (shown as Black Friday offers during that sales event).
- `four_stars_and_more` (boolean, optional): Only the products with a user rating of 4 stars or more.
- `min_discount_percent` (string, optional): Only the deals with at least this saving, in percent.

## Output

- `url` (string, required): The deals page on idealo.
- `page` (integer, required)
- `site` (string, required)
- `items` (array, required): Sponsored results first, then the deals in the order of the sort. Empty past the last page.
- `categories` (array, required): Categories of the deals, with how many each has. Pass an id as category_id.
- `category_id` (string | null, required)
- `filter_groups` (array, required): Filters the site offers for these deals, by group. Pass filter ids in filters, with the category_id.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Number of deals that fit, as the site counts them.

## FAQ

### What does "Get idealo.fr deals" do?

Get the deals page of the idealo.fr price comparison: the products whose price is lower than usual, with the site's filters (category, product type, maker, minimum saving, rating of 4 stars or more, short-term deals, price range) and its sort order. Returns one page of 60 deals: for each, the product id (the input of get-offers), title, characteristics, link, picture, lowest price, number of offers, user rating and review count, and the saving in percent. Sponsored results come first and are marked. The answer also gives the total number of deals, their categories and the filters of the page, with their ids. A page past the last returns an empty list.

### How do I automatically get idealo.fr deals on idealo.fr?

Ask an AI agent connected to Reduck to run reduck/idealo.fr/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/idealo.fr/get-deals

### Is there a idealo.fr API to get idealo.fr deals?

You do not need one. "Get idealo.fr deals" drives the real idealo.fr pages in a browser, so it works whether or not idealo.fr offers an API for this.

### What information do I need to provide?

Optional: page, sort, filters, price_max, price_min, category_id, short_term_deals, four_stars_and_more, min_discount_percent.

### What does it return?

It returns url, page, site, items, categories, category_id, filter_groups, has_next_page, total_results.

### Do I need to be logged in to idealo.fr?

No. It only uses pages of idealo.fr that are reachable without signing in.

### Does it change anything on idealo.fr, or only read data?

It only reads. It looks things up on idealo.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/idealo.fr/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/idealo.fr/get-deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/idealo.fr/get-deals
