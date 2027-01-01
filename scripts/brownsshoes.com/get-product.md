# Get Browns Shoes product

Automatically get Browns Shoes product on brownsshoes.com. Fetch one Browns Shoes (brownsshoes.com, Canada) product from its link or its handle: name, brand, gender, color, price and its currency, regular price before a reduction, discount, badges, pictures, delivery time, rating, number of reviews and the 20 latest reviews, description, features, materials, and the links of its other colors. The price already includes the reductions the badges name, such as Extra 25% off applied. sizes gives each size with its stock line (Only 1 left, Sold out), its price and its delivery and pickup times. Each color is a product of its own: rating and reviews cover all the colors of the style. The page shows no delivery price, so shipping_price is null. The store delivers in Canada only: zipCode takes a Canadian postal code, gives the delivery and pickup times of that place, and ships_to names it. A French link (/fr/) gives the page in French. A link whose product is gone fails with an error that says so.

- Site: brownsshoes.com
- Address: `reduck/brownsshoes.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brownsshoes.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brownsshoes.com/get-product
```

## Input

- `product` (string, required): The product's link on brownsshoes.com, or the last part of an English one (handle in search-products).
- `zipCode` (string, optional): A Canadian postal code, such as V6B 1A1, set in the store's location box. The delivery and pickup times are then those of that place.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay, with the store's reductions already taken off.
- `coupon` (string | null, required): Null: the store shows no coupon on its products. A badge such as Extra 25% off applied is already in price.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5, over every color of the style.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery time the page shows before a size is picked, such as 1-7 business days. sizes gives that of each size.
- `ships_to` (string | null, required): The place set with zipCode, as the store's location box names it. Null when none was set: the store then uses the browser's own place without naming it.
- `condition` (string | null, required): Null: the store states no condition.
- `list_price` (number | null, required): The regular price the page strikes through. Null when it strikes none.
- `availability` (string | null, required): The store's sold-out words when nothing is left, else the delivery line. sizes gives the stock line of each size.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `id` (string | null, optional)
- `fit` (string | null, optional): The fit that the reviews report, such as Fits true to size. Order a usual size.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `style` (string | null, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `gender` (string | null, optional)
- `handle` (string, optional): The last part of the product's link.
- `details` (array, optional)
- `reviews` (array, optional): The 20 latest reviews in the page's language.
- `category` (string | null, optional)
- `discount` (string | null, optional): The reduction as the page writes it, such as 38% off.
- `features` (array, optional)
- `breadcrumb` (array, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Browns Shoes product" do?

Fetch one Browns Shoes (brownsshoes.com, Canada) product from its link or its handle: name, brand, gender, color, price and its currency, regular price before a reduction, discount, badges, pictures, delivery time, rating, number of reviews and the 20 latest reviews, description, features, materials, and the links of its other colors. The price already includes the reductions the badges name, such as Extra 25% off applied. sizes gives each size with its stock line (Only 1 left, Sold out), its price and its delivery and pickup times. Each color is a product of its own: rating and reviews cover all the colors of the style. The page shows no delivery price, so shipping_price is null. The store delivers in Canada only: zipCode takes a Canadian postal code, gives the delivery and pickup times of that place, and ships_to names it. A French link (/fr/) gives the page in French. A link whose product is gone fails with an error that says so.

### How do I automatically get Browns Shoes product on brownsshoes.com?

Ask an AI agent connected to Reduck to run reduck/brownsshoes.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brownsshoes.com/get-product

### Is there a brownsshoes.com API to get Browns Shoes product?

You do not need one. "Get Browns Shoes product" drives the real brownsshoes.com pages in a browser, so it works whether or not brownsshoes.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, fit, url, name, brand, color, price, sizes, style, badges, colors, coupon, gender, handle, images, rating, details, reviews, category, currency, delivery, discount, features, ships_to, condition, breadcrumb, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to brownsshoes.com?

No. It only uses pages of brownsshoes.com that are reachable without signing in.

### Does it change anything on brownsshoes.com, or only read data?

It only reads. It looks things up on brownsshoes.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brownsshoes.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brownsshoes.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brownsshoes.com/get-product
