# Get a Swappa product

Automatically get a Swappa product on swappa.com. Read one product of Swappa, the US marketplace of used and refurbished tech, from its URL or its id (from search-products). Returns its title, brand, image, the lowest price for sale, the rating, review count and the reviews the page shows, its specs, and one page of its listings for sale (up to 50): each with code, URL, price in USD, condition, battery health, storage, color, carrier, model number, images, payment methods, headline and seller (name, rating, ships from, badges). Also returns the filters and sort the page offers on the listings; put them in the url query to read another view, and page=2 for the next page of listings. A product with nothing for sale returns an empty listings list. An unknown product is refused.

- Site: swappa.com
- Address: `reduck/swappa.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/swappa.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/swappa.com/get-product
```

## Input

- `id` (string, optional): Product slug from search-products, for example apple-iphone-15. Used when url is not given.
- `url` (string, optional): Product page, https://swappa.com/listings/<product>, as search-products returns it. Its query is kept, so a URL with the site's own filters (carrier, condition, color, storage, sort, page) reads that view of the listings.

## Output

- `id` (string, required)
- `url` (string, required)
- `title` (string, required)
- `listings` (array, required): The listings for sale on this page of the view (up to 50), in the page's order: each is one used or refurbished item from one seller.
- `brand` (string | null, optional)
- `specs` (array, optional)
- `rating` (number | null, optional): Average review rating, out of 5.
- `filters` (array, optional): The filters and the sort the page offers on its listings, with their values and the selected one. Pass name=value in the url query.
- `reviews` (array, optional): The reviews the product page shows (the most recent few). get-product-reviews returns all of them.
- `toggles` (array, optional): The on/off filters of the listings (warranty, credit cards, unlocked...). Pass name=on in the url query.
- `currency` (string, optional): USD.
- `image_url` (string | null, optional)
- `review_count` (integer | null, optional)
- `listings_total` (integer | null, optional): Number of listings for sale that match the view.
- `starting_price` (number | null, optional): Lowest price among the listings for sale, as the page shows it. Null when nothing is for sale.
- `listings_has_next_page` (boolean, optional): True when the view has another page of listings (pass the url with page=2).

## FAQ

### What does "Get a Swappa product" do?

Read one product of Swappa, the US marketplace of used and refurbished tech, from its URL or its id (from search-products). Returns its title, brand, image, the lowest price for sale, the rating, review count and the reviews the page shows, its specs, and one page of its listings for sale (up to 50): each with code, URL, price in USD, condition, battery health, storage, color, carrier, model number, images, payment methods, headline and seller (name, rating, ships from, badges). Also returns the filters and sort the page offers on the listings; put them in the url query to read another view, and page=2 for the next page of listings. A product with nothing for sale returns an empty listings list. An unknown product is refused.

### How do I automatically get a Swappa product on swappa.com?

Ask an AI agent connected to Reduck to run reduck/swappa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/swappa.com/get-product

### Is there a swappa.com API to get a Swappa product?

You do not need one. "Get a Swappa product" drives the real swappa.com pages in a browser, so it works whether or not swappa.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, brand, specs, title, rating, filters, reviews, toggles, currency, listings, image_url, review_count, listings_total, starting_price, listings_has_next_page.

### Do I need to be logged in to swappa.com?

No. It only uses pages of swappa.com that are reachable without signing in.

### Does it change anything on swappa.com, or only read data?

It only reads. It looks things up on swappa.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/swappa.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/swappa.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/swappa.com/get-product
