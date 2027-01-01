# Get Aigle product

Automatically get Aigle product on aigle.com. Get one product of aigle.com, in one colour, from its URL or its id: name, price, price before the discount, discount, pictures, badges, benefits, the sizes with those out of stock, the other colours with their ids, size advice, delivery line, returns, description, composition, care and the other sections of its page. Prices are for delivery in France unless country names another country of the shop's country picker: the price, the discount, the currency and the language are then those of that country's store. The page writes no stock line, so availability is its delivery line; available is false when every size is out of stock. It names the basket from which delivery is free, not the price of delivery, so shipping_price is null. The shop shows no ratings or reviews. site_messages are the offers at the top of the site. A product that is gone, or a link that opens another product, is refused.

- Site: aigle.com
- Address: `reduck/aigle.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aigle.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aigle.com/get-product
```

## Input

- `id` (string, optional): The product's id, with its colour, as Search Aigle products gives it ("NB99_noir").
- `url` (string, optional): The product's page on www.aigle.com (https://www.aigle.com/fr/fr/p/aiglentine-f2nl-NB99_noir.html). Give url or id. The country of the link is not used: see country.
- `country` (string, optional): Country of delivery, as a code ("BE", "DE", "US"), among those of the shop's country picker. Default: France.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: a product page shows none. site_messages gives the offers of the site.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The country of delivery, by the code of the flag that the shop's country picker shows.
- `condition` (string | null, required): Null: the shop states none.
- `list_price` (number | null, required): The price the page strikes through. Null when it strikes none.
- `availability` (string | null, required): The delivery line of the page, which writes no stock line.
- `review_count` (integer | null, required): Null: the shop shows no reviews.
- `shipping_price` (number | null, required): Null: the page names a basket from which delivery is free, not a price.
- `color` (string | null, optional)
- `model` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `benefits` (array, optional)
- `sections` (array, optional): The description, composition, care and other blocks of the page.
- `available` (boolean | null, optional): True when a size of this colour is in stock.
- `reference` (string | null, optional)
- `breadcrumb` (array, optional)
- `model_note` (string | null, optional)
- `price_text` (string | null, optional)
- `size_advice` (string | null, optional)
- `return_policy` (string | null, optional)
- `site_messages` (array, optional): The offers and delivery lines at the top of the site. They are for the whole basket.
- `discount_label` (string | null, optional)
- `delivery_details` (string | null, optional)

## FAQ

### What does "Get Aigle product" do?

Get one product of aigle.com, in one colour, from its URL or its id: name, price, price before the discount, discount, pictures, badges, benefits, the sizes with those out of stock, the other colours with their ids, size advice, delivery line, returns, description, composition, care and the other sections of its page. Prices are for delivery in France unless country names another country of the shop's country picker: the price, the discount, the currency and the language are then those of that country's store. The page writes no stock line, so availability is its delivery line; available is false when every size is out of stock. It names the basket from which delivery is free, not the price of delivery, so shipping_price is null. The shop shows no ratings or reviews. site_messages are the offers at the top of the site. A product that is gone, or a link that opens another product, is refused.

### How do I automatically get Aigle product on aigle.com?

Ask an AI agent connected to Reduck to run reduck/aigle.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aigle.com/get-product

### Is there a aigle.com API to get Aigle product?

You do not need one. "Get Aigle product" drives the real aigle.com pages in a browser, so it works whether or not aigle.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, color, model, price, sizes, badges, colors, coupon, images, rating, benefits, currency, delivery, sections, ships_to, available, condition, reference, breadcrumb, list_price, model_note, price_text, size_advice, availability, review_count, return_policy, site_messages, discount_label, shipping_price, delivery_details.

### Do I need to be logged in to aigle.com?

No. It only uses pages of aigle.com that are reachable without signing in.

### Does it change anything on aigle.com, or only read data?

It only reads. It looks things up on aigle.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aigle.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aigle.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aigle.com/get-product
