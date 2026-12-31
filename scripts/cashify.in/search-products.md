# Search Cashify refurbished products

Automatically search Cashify refurbished products on cashify.in. Search Cashify's store of refurbished phones and gadgets (India) by free text, with the sort the site offers (price, discount or popularity, up or down). Returns one page of 10 results: query, page, url, currency, search_type, has_next_page and items. Each item has its name, url (for Get Cashify product), id, price in rupees, the struck-through list_price, the gold_price members pay, the coupon (the card's line for the lower price with GOLD, Cashify's paid membership), images, availability ("Free Delivery", or "Out of Stock"), in_stock and stock_left, rating, delivery and shipping_price, cash on delivery, the assured_by label (Cashify Assured or Cashify Select), the badge (for example "Lowest Price"), tags, storage and RAM options, warranty and refund days. The results are the same for all of India and name no place, so ships_to is null: Get Cashify product takes a postal code and gives the delivery date. Cashify never answers a search with nothing: past the products that match its words it goes on with the products closest to them, and search_type then is not "k". A page can hold fewer than 10 results and still be followed by more: has_next_page is false only when a page comes back empty.

- Site: cashify.in
- Address: `reduck/cashify.in/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashify.in/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashify.in/search-products
```

## Input

- `query` (string, required): Free-text search, for example "iphone 13".
- `page` (integer, optional): Result page, 10 results each. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: price (low to high, high to low), discount, popularity. Omit for the site's relevance order.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): INR: Cashify shows every price in Indian rupees.
- `has_next_page` (boolean, required)
- `search_type` (string | null, optional): How Cashify matched the query: "k" for its words; another value when it shows the closest products instead.

## FAQ

### What does "Search Cashify refurbished products" do?

Search Cashify's store of refurbished phones and gadgets (India) by free text, with the sort the site offers (price, discount or popularity, up or down). Returns one page of 10 results: query, page, url, currency, search_type, has_next_page and items. Each item has its name, url (for Get Cashify product), id, price in rupees, the struck-through list_price, the gold_price members pay, the coupon (the card's line for the lower price with GOLD, Cashify's paid membership), images, availability ("Free Delivery", or "Out of Stock"), in_stock and stock_left, rating, delivery and shipping_price, cash on delivery, the assured_by label (Cashify Assured or Cashify Select), the badge (for example "Lowest Price"), tags, storage and RAM options, warranty and refund days. The results are the same for all of India and name no place, so ships_to is null: Get Cashify product takes a postal code and gives the delivery date. Cashify never answers a search with nothing: past the products that match its words it goes on with the products closest to them, and search_type then is not "k". A page can hold fewer than 10 results and still be followed by more: has_next_page is false only when a page comes back empty.

### How do I automatically search Cashify refurbished products on cashify.in?

Ask an AI agent connected to Reduck to run reduck/cashify.in/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashify.in/search-products

### Is there a cashify.in API to search Cashify refurbished products?

You do not need one. "Search Cashify refurbished products" drives the real cashify.in pages in a browser, so it works whether or not cashify.in offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, search_type, has_next_page.

### Do I need to be logged in to cashify.in?

No. It only uses pages of cashify.in that are reachable without signing in.

### Does it change anything on cashify.in, or only read data?

It only reads. It looks things up on cashify.in and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashify.in/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashify.in/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashify.in/search-products
