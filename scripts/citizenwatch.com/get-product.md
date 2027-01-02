# Get Citizen watch

Automatically get Citizen watch on citizenwatch.com. Read one watch of citizenwatch.com, by its link or its model number. Returns its name, price, list_price (the price struck through), currency, promotions as the page words them, coupon (an extra discount that only the cart applies), availability (the stock line, such as Sold Out or Temporarily Out of Stock, else the store's delivery line), delivery and shipping_price, pictures, badges, band sizes, description, specifications, rating, review_count and the reviews of its page (the 10 newest in the US, the 4 of the page in Canada, none in Mexico). country picks the store: US (the default, in US dollars), CA (Canadian dollars) or MX (Mexican pesos, in Spanish); without it, a link to the Canadian or Mexican store reads that store. Citizen's UK store is another site, so GB is refused. A model that the store does not sell fails with an error that says so.

- Site: citizenwatch.com
- Address: `reduck/citizenwatch.com/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/citizenwatch.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/citizenwatch.com/get-product
```

## Input

- `product` (string, required): The url or the id of a product, as search-products gives them: https://www.citizenwatch.com/us/en/product/NJ0150-56E or NJ0150-56E.
- `country` (string, optional): The store to read, which delivers to its own country: US, CA or MX, as the site's region picker offers. Omit for the store of the link, else US.

## Output

- `id` (string, required): The model number.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, without the coupon. Null when the page shows none.
- `badges` (array, required): For example New, Limited Edition or DISCONTINUED.
- `coupon` (string | null, required): An extra discount that price does not include, in the page's words, for example "Extra 10% Off*, discount applied in cart at checkout." Null when the page shows none.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): Average out of 5. Null when no one rated it, and in Mexico, where the store shows no rating.
- `country` (string, required): The country of the store read.
- `options` (array, required): The choices of the US page, such as the band sizes that the store fits for free.
- `reviews` (array | null, required): The reviews the page shows first. Null when the site did not answer for them.
- `currency` (string | null, required)
- `delivery` (string | null, required): The store's delivery line, the same for all its products.
- `ships_to` (string | null, required): The store's name in the site's region picker, for example "Canada (EN)".
- `condition` (string | null, required): Null: the store sells new watches and states no condition.
- `list_price` (number | null, required): The price struck through beside price. Null when none.
- `promotions` (array, required): Every offer line under the price, for example "Save 20%. Price as shown."
- `availability` (string | null, required): The stock line, which the page shows only when the watch cannot be ordered, else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 while the store's banner says that delivery is free. Null when it does not.
- `specifications` (array, required)
- `brand` (string | null, optional)
- `subtitle` (string | null, optional): The line under the name, such as the movement ("Eco-Drive"). Null when the product has none.
- `breadcrumb` (array | null, optional): The category path. Null in the US, where it is not read.
- `price_text` (string | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Citizen watch" do?

Read one watch of citizenwatch.com, by its link or its model number. Returns its name, price, list_price (the price struck through), currency, promotions as the page words them, coupon (an extra discount that only the cart applies), availability (the stock line, such as Sold Out or Temporarily Out of Stock, else the store's delivery line), delivery and shipping_price, pictures, badges, band sizes, description, specifications, rating, review_count and the reviews of its page (the 10 newest in the US, the 4 of the page in Canada, none in Mexico). country picks the store: US (the default, in US dollars), CA (Canadian dollars) or MX (Mexican pesos, in Spanish); without it, a link to the Canadian or Mexican store reads that store. Citizen's UK store is another site, so GB is refused. A model that the store does not sell fails with an error that says so.

### How do I automatically get Citizen watch on citizenwatch.com?

Ask an AI agent connected to Reduck to run reduck/citizenwatch.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citizenwatch.com/get-product

### Is there a citizenwatch.com API to get Citizen watch?

You do not need one. "Get Citizen watch" drives the real citizenwatch.com pages in a browser, so it works whether or not citizenwatch.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, country, options, reviews, currency, delivery, ships_to, subtitle, condition, breadcrumb, list_price, price_text, promotions, description, availability, review_count, shipping_price, specifications.

### Do I need to be logged in to citizenwatch.com?

No. It only uses pages of citizenwatch.com that are reachable without signing in.

### Does it change anything on citizenwatch.com, or only read data?

It only reads. It looks things up on citizenwatch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/citizenwatch.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citizenwatch.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/citizenwatch.com/get-product
