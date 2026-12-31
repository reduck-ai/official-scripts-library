# Get Cărturești product

Automatically get Cărturești product on carturesti.ro. Read one product page of Cărturești (Romanian bookshop) from its URL or its id. Returns name, subtitle, by (author or brand), price and list_price in lei (RON), discount and its terms, availability in the site's words, delivery and delivery_options, terms (for example free delivery above 150 lei), the offers it takes part in (some, such as "1+1", work in the cart), rating out of 5 with its count and breakdown, the reviews on the page, images, attributes (language, publisher, pages, ISBN, size…), breadcrumb, description and other text sections. Each size or edition is a product of its own on this site. price is null when the product is unavailable. shipping_price is null: the page gives only the basket total that makes delivery free. An id or a link with no product fails with the cause not_found.

- Site: carturesti.ro
- Address: `reduck/carturesti.ro/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carturesti.ro/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carturesti.ro/get-product
```

## Input

- `id` (string, optional): The product's id, as id in Search Cărturești products: the number that ends its URL.
- `url` (string, optional): The product's page on carturesti.ro, as url in Search Cărturești products. Give this or id.

## Output

- `by` (string | null, required)
- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay now, in currency. Null when the page shows none (an unavailable product).
- `terms` (array, required): The lines under the price: free delivery threshold, returns, gift wrap.
- `coupon` (string | null, required): Null: the product page shows no coupon. offers gives the offers that apply in the cart.
- `images` (array, required)
- `offers` (array, required): The site's offers this product takes part in.
- `rating` (number | null, required): Average, out of 5. Null when nobody rated it.
- `reviews` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery line of the page, in its words. Null when it shows none.
- `discount` (string | null, required): The discount as the page writes it, for example "30% reducere". It is already taken off price.
- `sections` (array, required)
- `ships_to` (string | null, required): Null: the site names no delivery place before checkout.
- `subtitle` (string | null, required)
- `condition` (string | null, required): Null: the page states none.
- `attributes` (object, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck-through price beside price. Null when there is none.
- `description` (string | null, required)
- `availability` (string | null, required): The stock line, in the site's words: "În stoc", "Stoc limitat", "Stoc furnizor", "Doar în librărie" (in shops only), "Precomandă", "Indisponibil".
- `review_count` (integer | null, required): The number of ratings beside rating. Null when nobody rated it.
- `discount_terms` (string | null, required): What the page says of the discount: the reference price and where it applies.
- `shipping_price` (number | null, required): Null: the page shows no delivery price, only the basket total that makes it free (in terms).
- `delivery_options` (array, required): Every delivery line of the page.
- `rating_breakdown` (object | null, required): Number of ratings for each number of stars, 1 to 5. Null when nobody rated it.
- `written_review_count` (integer, required): The number of written reviews. The page shows the first 6 of them, in reviews.

## FAQ

### What does "Get Cărturești product" do?

Read one product page of Cărturești (Romanian bookshop) from its URL or its id. Returns name, subtitle, by (author or brand), price and list_price in lei (RON), discount and its terms, availability in the site's words, delivery and delivery_options, terms (for example free delivery above 150 lei), the offers it takes part in (some, such as "1+1", work in the cart), rating out of 5 with its count and breakdown, the reviews on the page, images, attributes (language, publisher, pages, ISBN, size…), breadcrumb, description and other text sections. Each size or edition is a product of its own on this site. price is null when the product is unavailable. shipping_price is null: the page gives only the basket total that makes delivery free. An id or a link with no product fails with the cause not_found.

### How do I automatically get Cărturești product on carturesti.ro?

Ask an AI agent connected to Reduck to run reduck/carturesti.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carturesti.ro/get-product

### Is there a carturesti.ro API to get Cărturești product?

You do not need one. "Get Cărturești product" drives the real carturesti.ro pages in a browser, so it works whether or not carturesti.ro offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns by, id, url, name, price, terms, coupon, images, offers, rating, reviews, currency, delivery, discount, sections, ships_to, subtitle, condition, attributes, breadcrumb, list_price, description, availability, review_count, discount_terms, shipping_price, delivery_options, rating_breakdown, written_review_count.

### Do I need to be logged in to carturesti.ro?

No. It only uses pages of carturesti.ro that are reachable without signing in.

### Does it change anything on carturesti.ro, or only read data?

It only reads. It looks things up on carturesti.ro and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carturesti.ro/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carturesti.ro/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carturesti.ro/get-product
