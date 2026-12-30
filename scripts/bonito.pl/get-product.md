# Get Bonito product

Automatically get Bonito product on bonito.pl. Fetch one product page of bonito.pl, a Polish shop for books, toys, games and household goods, by its URL or its numeric id. Returns name, price in Polish zloty, the earlier or cover price the page shows, pictures, stock line, dispatch date, delivery options with their prices, badges, breadcrumb, description, attributes, barcode, average rating, review count and every review on the page. delivery is the first delivery option with a price of its own, and shipping_price is what it costs: 0 when the page says delivery is free. An unavailable product keeps its price, with its stock line saying so and no delivery. A product that does not exist fails with an error that says so. The shop delivers in Poland and its pages offer no choice of place.

- Site: bonito.pl
- Address: `reduck/bonito.pl/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonito.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonito.pl/get-product
```

## Input

- `id` (string, optional): The product's numeric id, as Search Bonito products gives it. Used when url is not given.
- `url` (string, optional): The product's page, as Search Bonito products gives it. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What to do to pay less than price. Null: the shop's product pages show no coupon and no code, as a promotion is already in the price.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option the page lists with its price, or its free delivery line.
- `ships_to` (string | null, required): Null: the page names no place for its delivery.
- `condition` (string | null, required): Null: the shop's pages state no condition.
- `availability` (string | null, required): The stock line of the page, or the release date of a product not yet out.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of the option in delivery. 0 when the page says delivery is free. Null when the page shows no delivery, as for an unavailable product.
- `ean` (string | null, optional)
- `badges` (array, optional)
- `reviews` (array, optional)
- `dispatch` (string | null, optional): The line that says when the shop sends the product.
- `attributes` (object, optional): The rows of the page's details section, such as author, publisher, format and barcode.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The first of reference_prices that is above price. Null when the page shows none above it.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `delivery_lines` (array, optional): Every delivery and collection line beside the price, as the page writes them, the free delivery threshold included.
- `delivery_options` (array, optional): The options of the page's delivery section.
- `list_price_label` (string | null, optional): What the page calls list_price: the cover price, or the lowest price of the 30 days before the reduction.
- `reference_prices` (array, optional): Every other price beside the price, with its label as the page writes it. A lowest price of 30 days can be below the price of today.
- `buyers_last_30_days` (integer | null, optional)

## FAQ

### What does "Get Bonito product" do?

Fetch one product page of bonito.pl, a Polish shop for books, toys, games and household goods, by its URL or its numeric id. Returns name, price in Polish zloty, the earlier or cover price the page shows, pictures, stock line, dispatch date, delivery options with their prices, badges, breadcrumb, description, attributes, barcode, average rating, review count and every review on the page. delivery is the first delivery option with a price of its own, and shipping_price is what it costs: 0 when the page says delivery is free. An unavailable product keeps its price, with its stock line saying so and no delivery. A product that does not exist fails with an error that says so. The shop delivers in Poland and its pages offer no choice of place.

### How do I automatically get Bonito product on bonito.pl?

Ask an AI agent connected to Reduck to run reduck/bonito.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonito.pl/get-product

### Is there a bonito.pl API to get Bonito product?

You do not need one. "Get Bonito product" drives the real bonito.pl pages in a browser, so it works whether or not bonito.pl offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, price, badges, coupon, images, rating, reviews, currency, delivery, dispatch, ships_to, condition, attributes, breadcrumb, list_price, price_text, description, availability, review_count, delivery_lines, shipping_price, delivery_options, list_price_label, reference_prices, buyers_last_30_days.

### Do I need to be logged in to bonito.pl?

No. It only uses pages of bonito.pl that are reachable without signing in.

### Does it change anything on bonito.pl, or only read data?

It only reads. It looks things up on bonito.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonito.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonito.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonito.pl/get-product
