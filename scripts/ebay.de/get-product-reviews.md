# Get eBay.de product reviews

Automatically get eBay.de product reviews on ebay.de. Read the reviews of one ebay.de catalog product, page by page, from its product id (the epid that get-product returns), in the orders of the site's sort menu (relevant, newest, highest or lowest rating first) and for all items, new items or used items, as the tabs of the reviews page. Returns the product name, its average rating out of 5 and its rating count, the review count, and for each review its id, stars, author, date, title and text as written, eBay's attribute lines as written (for example Bestätigter Kauf, Artikelzustand, Verkauft von) and the helpful and not helpful vote counts. A page holds 10 reviews; on page 1 eBay can add its highlighted reviews. Pass page 2, 3 and so on while has_next_page is true. A page after the last one returns an empty list. A product id that eBay does not know fails with an error that says so. Texts are in German.

- Site: ebay.de
- Address: `reduck/ebay.de/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.de/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.de/get-product-reviews
```

## Input

- `epid` (string, required): eBay catalog product id (epid), as get-product returns it, for example 6052940421.
- `page` (integer, optional): Page of 10 reviews. Pass the next page while has_next_page is true.
- `sort` (string, optional): The order of the site's sort menu: relevant (Relevanteste), newest (Neueste), rating_high (highest rating first), rating_low (lowest rating first).
- `condition` (string, optional): The tabs of the reviews page: all reviews, reviews of new items (Neu), or of used items (Gebraucht).

## Output

- `url` (string, required)
- `epid` (string, required)
- `page` (integer, required)
- `reviews` (array, required): The reviews of this page, in the chosen order.
- `has_next_page` (boolean, required)
- `sort` (string, optional)
- `rating` (number | null, optional): Average stars out of 5, of the reviews of the chosen condition.
- `condition` (string, optional)
- `product_name` (string | null, optional)
- `rating_count` (integer | null, optional): How many ratings the average is made of.
- `review_count` (integer | null, optional): How many written reviews the product has for the chosen condition, as eBay counts them.

## FAQ

### What does "Get eBay.de product reviews" do?

Read the reviews of one ebay.de catalog product, page by page, from its product id (the epid that get-product returns), in the orders of the site's sort menu (relevant, newest, highest or lowest rating first) and for all items, new items or used items, as the tabs of the reviews page. Returns the product name, its average rating out of 5 and its rating count, the review count, and for each review its id, stars, author, date, title and text as written, eBay's attribute lines as written (for example Bestätigter Kauf, Artikelzustand, Verkauft von) and the helpful and not helpful vote counts. A page holds 10 reviews; on page 1 eBay can add its highlighted reviews. Pass page 2, 3 and so on while has_next_page is true. A page after the last one returns an empty list. A product id that eBay does not know fails with an error that says so. Texts are in German.

### How do I automatically get eBay.de product reviews on ebay.de?

Ask an AI agent connected to Reduck to run reduck/ebay.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/get-product-reviews

### Is there a ebay.de API to get eBay.de product reviews?

You do not need one. "Get eBay.de product reviews" drives the real ebay.de pages in a browser, so it works whether or not ebay.de offers an API for this.

### What information do I need to provide?

Required: epid. Optional: page, sort, condition.

### What does it return?

It returns url, epid, page, sort, rating, reviews, condition, product_name, rating_count, review_count, has_next_page.

### Do I need to be logged in to ebay.de?

No. It only uses pages of ebay.de that are reachable without signing in.

### Does it change anything on ebay.de, or only read data?

It only reads. It looks things up on ebay.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.de/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.de/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.de/get-product-reviews
