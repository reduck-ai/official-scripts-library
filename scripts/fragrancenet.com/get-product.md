# Get FragranceNet product

Automatically get FragranceNet product on fragrancenet.com. Read one product of FragranceNet.com from its page URL (as Search FragranceNet products and List FragranceNet deals return it) or its item number. The number after # in the URL selects the size, shade or tester; without it, the page shows its default one. Returns the name, brand, the price as the page asks it ("Our Price"), the retail price before the discount when the page shows one, the lower price the page gives once its coupon is activated (coupon_price), pictures, the stock line ("HURRY, ONLY 5 LEFT!") or else the delivery line, the rating and review count, the condition ("Tester"), the description, every size or shade with its item number, price and stock, and the reviews the page shows (the 5 newest). A sold-out item has a null price, a null availability and in_stock false. shipping_price is null, as the page only says that delivery is free over an order minimum. Prices are in US dollars. The store's product pages take no postcode and no country, and name no delivery place, so ships_to is null. An item the store no longer has fails with cause not_found, and a URL that is not a product page is refused.

- Site: fragrancenet.com
- Address: `reduck/fragrancenet.com/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fragrancenet.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fragrancenet.com/get-product
```

## Input

- `url` (string, required): The product's page on www.fragrancenet.com, with # and an item number to select a size or shade (https://www.fragrancenet.com/cologne/giorgio-armani/acqua-di-gio/edt#126343), or the item number alone (126343).

## Output

- `sku` (string, required): The item number of the size or shade shown ("Item #" on the page).
- `url` (string, required)
- `name` (string, required): The product's name with its size, as the store writes it, for example "Acqua Di Gio Eau De Toilette Spray 3.4 oz".
- `brand` (string | null, required)
- `price` (number | null, required): The price the page asks for the item shown ("Our Price"), without the coupon. Null when it is sold out.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, with its order minimum.
- `in_stock` (boolean, required)
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): The label of a tester or an unboxed item ("Tester"). Null for any other item.
- `availability` (string | null, required): The stock line of the page, else its delivery line. Null when the item is sold out: the page then only offers a notification.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page only says that delivery is free over an order minimum.
- `badges` (array, optional)
- `gender` (string | null, optional)
- `notice` (string | null, optional): The warning the page shows on the item, for example on a travel spray.
- `heading` (string | null, optional): The heading of the page.
- `reviews` (array, optional): The reviews the page shows first: the 5 newest.
- `variant` (string | null, optional): The line under the heading: the size or shade shown.
- `variants` (array, optional): Every size, shade or type the page offers. When a product has two options (a size and a colour), each value of an option is given with one item that has it.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through retail price. Null when the page shows none.
- `description` (string | null, optional)
- `ingredients` (string | null, optional)
- `coupon_price` (number | null, optional): The price the page gives once its coupon is activated ("Price with Coupon"). Null when the page shows none.
- `coupon_saving` (string | null, optional): The saving beside the coupon price, as the page writes it, against the retail price.

## FAQ

### What does "Get FragranceNet product" do?

Read one product of FragranceNet.com from its page URL (as Search FragranceNet products and List FragranceNet deals return it) or its item number. The number after # in the URL selects the size, shade or tester; without it, the page shows its default one. Returns the name, brand, the price as the page asks it ("Our Price"), the retail price before the discount when the page shows one, the lower price the page gives once its coupon is activated (coupon_price), pictures, the stock line ("HURRY, ONLY 5 LEFT!") or else the delivery line, the rating and review count, the condition ("Tester"), the description, every size or shade with its item number, price and stock, and the reviews the page shows (the 5 newest). A sold-out item has a null price, a null availability and in_stock false. shipping_price is null, as the page only says that delivery is free over an order minimum. Prices are in US dollars. The store's product pages take no postcode and no country, and name no delivery place, so ships_to is null. An item the store no longer has fails with cause not_found, and a URL that is not a product page is refused.

### How do I automatically get FragranceNet product on fragrancenet.com?

Ask an AI agent connected to Reduck to run reduck/fragrancenet.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fragrancenet.com/get-product

### Is there a fragrancenet.com API to get FragranceNet product?

You do not need one. "Get FragranceNet product" drives the real fragrancenet.com pages in a browser, so it works whether or not fragrancenet.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, brand, price, badges, gender, images, notice, rating, heading, reviews, variant, currency, delivery, in_stock, ships_to, variants, condition, breadcrumb, list_price, description, ingredients, availability, coupon_price, review_count, coupon_saving, shipping_price.

### Do I need to be logged in to fragrancenet.com?

No. It only uses pages of fragrancenet.com that are reachable without signing in.

### Does it change anything on fragrancenet.com, or only read data?

It only reads. It looks things up on fragrancenet.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fragrancenet.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fragrancenet.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fragrancenet.com/get-product
