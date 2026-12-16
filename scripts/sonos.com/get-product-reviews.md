# Get Sonos US product reviews

Automatically get Sonos US product reviews on sonos.com. Read the customer reviews of one product of Sonos's US store (sonos.com/en-us), from its URL or id (as search-products and get-product give them), one page of 5 at a time. In the reviews panel's default order every page can be read with page; the other sorts of the panel (most recent, most helpful, lowest rated, highest rated, oldest, with images first) can be read on page 1 only, because Sonos links no other page of a sort, and a later page with such a sort fails with a UserError. Returns the total, the number of pages, whether a next page exists, and each review's id, title, text, rating, nickname, location, date, verified-buyer and staff badges, bottom line, helpful votes, the tags it carries (pros, cons, best uses...) and its pictures. A product with no review returns an empty list; an unknown id fails with a UserError.

- Site: sonos.com
- Address: `reduck/sonos.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sonos.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sonos.com/get-product-reviews
```

## Input

- `product` (string, required): The product's URL (https://www.sonos.com/en-us/shop/era-100-black) or its id (era-100-black), as search-products and get-product return them. All colors of a product share their reviews.
- `page` (integer, optional): Page of 5 reviews to read, from 1, in the default order. pages_total says how many there are. With another sort only page 1 can be read: Sonos links no other page of a sort.
- `sort` (string, optional): Order of the reviews panel: default (the panel's own order, shown as Language; every page can be read), or, for page 1 only, newest (Most Recent), mosthelpful, lowestrating, highestrating, oldest, mediasort (Images first).

## Output

- `url` (string, required): Product page read.
- `page` (integer, required)
- `sort` (string, required)
- `reviews` (array, required): The reviews of the page, in the sort's order.
- `product_id` (string, required): Id of the product page read.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): Number of reviews of the product, 0 when it has none.
- `page_size` (integer | null, optional)
- `pages_total` (integer | null, optional)
- `review_page_id` (string | null, optional): Id under which Sonos files the reviews, shared by every color (e.g. era-100).

## FAQ

### What does "Get Sonos US product reviews" do?

Read the customer reviews of one product of Sonos's US store (sonos.com/en-us), from its URL or id (as search-products and get-product give them), one page of 5 at a time. In the reviews panel's default order every page can be read with page; the other sorts of the panel (most recent, most helpful, lowest rated, highest rated, oldest, with images first) can be read on page 1 only, because Sonos links no other page of a sort, and a later page with such a sort fails with a UserError. Returns the total, the number of pages, whether a next page exists, and each review's id, title, text, rating, nickname, location, date, verified-buyer and staff badges, bottom line, helpful votes, the tags it carries (pros, cons, best uses...) and its pictures. A product with no review returns an empty list; an unknown id fails with a UserError.

### How do I automatically get Sonos US product reviews on sonos.com?

Ask an AI agent connected to Reduck to run reduck/sonos.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/get-product-reviews

### Is there a sonos.com API to get Sonos US product reviews?

You do not need one. "Get Sonos US product reviews" drives the real sonos.com pages in a browser, so it works whether or not sonos.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: page, sort.

### What does it return?

It returns url, page, sort, reviews, page_size, product_id, pages_total, has_next_page, total_results, review_page_id.

### Do I need to be logged in to sonos.com?

No. It only uses pages of sonos.com that are reachable without signing in.

### Does it change anything on sonos.com, or only read data?

It only reads. It looks things up on sonos.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sonos.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sonos.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sonos.com/get-product-reviews
