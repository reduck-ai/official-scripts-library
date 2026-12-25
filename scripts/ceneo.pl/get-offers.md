# Get Ceneo.pl offers

Automatically get Ceneo.pl offers on ceneo.pl. Get one product of the Ceneo.pl price comparison (Poland) by its product id or link, with every shop's offer the page lists. The product: name, brand, category path, summary, every picture, the price the page puts first with its shop, the lowest and highest price and number of offers, user rating and review count, variants with their own product ids, data sheet, the summary of the reviews and the reviews the page shows. Each offer: the shop, the offer's title, price in złoty, delivery cost line, when it ships, the shop's rating and number of reviews, the shop's promotion label, whether it is bought on Ceneo itself (Kup teraz), and the link to the shop through Ceneo. An offer's shop can list another item under the product, such as an empty box: read its title. Sponsored offers are marked. A product with no offer returns an empty list. An unknown product id fails with an error that says so.

- Site: ceneo.pl
- Address: `reduck/ceneo.pl/get-offers`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ceneo.pl/get-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ceneo.pl/get-offers
```

## Input

- `url` (string, optional): A ceneo.pl/<id> product link, in place of product_id.
- `product_id` (string, optional): Ceneo product id: the product_id of search-offers or list_deals, or the number in a product link.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page puts first, that of seller. It is not always the lowest: see low_price. Null when no shop offers the product.
- `images` (array, required)
- `offers` (array, required): Every offer, in the page's order: the sponsored ones first.
- `currency` (string | null, required)
- `product_id` (string, required)
- `brand` (string | null, optional)
- `rating` (number | null, optional): User rating out of 5. Null when no one rated it.
- `seller` (string | null, optional): The shop of price, when the page names it.
- `details` (array, optional): The data sheet, row by row, with the heading of its group.
- `reviews` (array, optional): The reviews the product page shows.
- `summary` (string | null, optional)
- `variants` (array, optional)
- `low_price` (number | null, optional)
- `breadcrumb` (array, optional)
- `high_price` (number | null, optional)
- `offer_count` (integer | null, optional): The number of offers the page declares.
- `review_count` (integer | null, optional)
- `review_summary` (string | null, optional): The summary of the reviews that the site writes with a model.
- `recently_bought` (string | null, optional): How many were bought in the last 90 days, as the site writes it.

## FAQ

### What does "Get Ceneo.pl offers" do?

Get one product of the Ceneo.pl price comparison (Poland) by its product id or link, with every shop's offer the page lists. The product: name, brand, category path, summary, every picture, the price the page puts first with its shop, the lowest and highest price and number of offers, user rating and review count, variants with their own product ids, data sheet, the summary of the reviews and the reviews the page shows. Each offer: the shop, the offer's title, price in złoty, delivery cost line, when it ships, the shop's rating and number of reviews, the shop's promotion label, whether it is bought on Ceneo itself (Kup teraz), and the link to the shop through Ceneo. An offer's shop can list another item under the product, such as an empty box: read its title. Sponsored offers are marked. A product with no offer returns an empty list. An unknown product id fails with an error that says so.

### How do I automatically get Ceneo.pl offers on ceneo.pl?

Ask an AI agent connected to Reduck to run reduck/ceneo.pl/get-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ceneo.pl/get-offers

### Is there a ceneo.pl API to get Ceneo.pl offers?

You do not need one. "Get Ceneo.pl offers" drives the real ceneo.pl pages in a browser, so it works whether or not ceneo.pl offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns url, name, brand, price, images, offers, rating, seller, details, reviews, summary, currency, variants, low_price, breadcrumb, high_price, product_id, offer_count, review_count, review_summary, recently_bought.

### Do I need to be logged in to ceneo.pl?

No. It only uses pages of ceneo.pl that are reachable without signing in.

### Does it change anything on ceneo.pl, or only read data?

It only reads. It looks things up on ceneo.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ceneo.pl/get-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ceneo.pl/get-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ceneo.pl/get-offers
