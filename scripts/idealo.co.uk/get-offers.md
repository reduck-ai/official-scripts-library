# Get idealo.co.uk offers

Automatically get idealo.co.uk offers on idealo.co.uk. Get an idealo.co.uk product with its offers from many shops, prices in pounds and its reviews.

- Site: idealo.co.uk
- Address: `reduck/idealo.co.uk/get-offers`
- Updated: 2026-12-05 (v5)
- Author: Reduck AI (reduck)

## About

Use it to find the best price for a product. You get the product's details, editors' strong and weak points, ratings, and one page of offers and of reviews. Each offer gives the shop, price with delivery, delivery date and return policy. You can sort offers and keep only new or used ones. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/idealo.co.uk/get-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/idealo.co.uk/get-offers
```

## Input

- `product_id` (string, required): idealo product id: the product_id of search-products or get-deals, or the number in a product link. A product has the same id on every idealo site.
- `sort` (string, optional): Order of the offers: by price, or by price with delivery.
- `condition` (string, optional): The offers to list: new ones, or used and refurbished ones.
- `free_return` (boolean, optional): Only the offers with free return.
- `offers_page` (integer, optional): Page of the offer list, 20 offers a page. offers_has_next_page says when to stop.
- `reviews_page` (integer, optional): Page of the reviews, 10 reviews a page. reviews_has_next_page says when to stop.
- `reviews_sort` (string, optional): Order of the reviews, as the site offers it: the reviews of idealo's partners first (the site's default), the most relevant first, or the newest first.
- `fast_delivery` (boolean, optional): Only the offers that the site marks as fast delivery.

## Output

- `url` (string, required): The product page.
- `name` (string | null, required)
- `site` (string, required): The idealo site: fr, de or uk.
- `price` (number | null, required): The lowest price of the offers returned, in currency. Null when no offer has a price.
- `images` (array, required): Every picture of the gallery, at its largest size, main picture first.
- `offers` (array, required): One page of the offer list, in the order of the sort. Empty past the last page, or when no offer fits the filters.
- `reviews` (array, required): One page of the reviews, in the order of reviews_sort. Empty past the last page.
- `currency` (string | null, required): The currency of price, as a code: the first offer's.
- `image_url` (string | null, required): Main picture of the product, at its largest size.
- `product_id` (string, required)
- `offers_has_next_page` (boolean, required)
- `reviews_has_next_page` (boolean, required)
- `faqs` (array, optional): The questions and answers of the page.
- `gtin` (string | null, optional): The product's GTIN (EAN), as the page declares it.
- `brand` (string | null, optional)
- `rating` (object, optional)
- `details` (array, optional): The product data sheet, row by row, with the heading of its group.
- `variants` (array, optional): The variants the page offers (a pack size, a color, a capacity), each a product of its own. Empty when the product has none.
- `condition` (string, optional): The condition of the listed offers: new or used.
- `editorial` (array, optional): The strong and weak points that idealo's editors wrote, as titled lists in the page's order. Empty when the page shows none.
- `breadcrumb` (array, optional): The category path, top first.
- `highlights` (array, optional): The short overview under the title, in the site's words.
- `offers_page` (integer, optional)
- `price_range` (object | null, optional): Lowest and highest price of the new offers, and their number, as the page declares them.
- `reviews_page` (integer, optional)
- `prices_abroad` (array, optional): The lowest price of this product on each idealo site that compares it. get-product of that site takes the same product_id. Empty when the page shows none.
- `reviews_total` (integer | null, optional): Number of reviews in all.
- `new_price_from` (object | null, optional): The lowest price of the new offers, with the label of its tab. Null when the page shows no such tab.
- `review_summary` (string | null, optional): The summary of the reviews that the site writes with a model. Null when the page shows none.
- `used_price_from` (object | null, optional): The lowest price of the used and refurbished offers, with the label of its tab. Null when the page shows no such tab.

## FAQ

### What does "Get idealo.co.uk offers" do?

Get one product of the idealo.co.uk price comparison by its product id: its title, brand, GTIN, category path, every picture, short overview, data sheet, the strong and weak points idealo's editors wrote, questions and answers, variants, user rating with the number of reviews per star and the summary of the reviews, the lowest price on each other idealo site, and one page of the offer list and of the reviews. Each offer gives the shop, the marketplace seller, the price, the price with delivery, the delivery date, the carriers, the return policy, the payment methods, the shop's rating, its logo and the link to the offer. Prices are in pounds; the prices on other idealo sites are converted to pounds by the site. The offer list shows new or used offers, sorted by price or by price with delivery, and only fast delivery or free return when you ask; it has 20 offers a page. The reviews come 10 a page, in the order you choose. A page past the last returns an empty list. An unknown product id fails with a message that says so.

### How do I automatically get idealo.co.uk offers on idealo.co.uk?

Ask an AI agent connected to Reduck to run reduck/idealo.co.uk/get-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/idealo.co.uk/get-offers

### Is there a idealo.co.uk API to get idealo.co.uk offers?

You do not need one. "Get idealo.co.uk offers" drives the real idealo.co.uk pages in a browser, so it works whether or not idealo.co.uk offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: sort, condition, free_return, offers_page, reviews_page, reviews_sort, fast_delivery.

### What does it return?

It returns url, faqs, gtin, name, site, brand, price, images, offers, rating, details, reviews, currency, variants, condition, editorial, image_url, breadcrumb, highlights, product_id, offers_page, price_range, reviews_page, prices_abroad, reviews_total, new_price_from, review_summary, used_price_from, offers_has_next_page, reviews_has_next_page.

### Do I need to be logged in to idealo.co.uk?

No. It only uses pages of idealo.co.uk that are reachable without signing in.

### Does it change anything on idealo.co.uk, or only read data?

It only reads. It looks things up on idealo.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/idealo.co.uk/get-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/idealo.co.uk/get-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/idealo.co.uk/get-offers
