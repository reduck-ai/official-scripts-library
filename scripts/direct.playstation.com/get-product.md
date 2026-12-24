# Get PlayStation Direct product

Automatically get PlayStation Direct product on direct.playstation.com. Read one product page of PlayStation Direct (direct.playstation.com, US store): name, price and currency, regular price and deal dates when reduced, what the buy box shows (availability: its stock line, such as Currently Unavailable; button_label: Add to Cart or Sign In to Buy), the condition when the name states one, whether a shopper who is not signed in can add it to the cart (purchasable), pre-order and release date, gallery pictures, description, the bulleted sections of the page (for example Features and What's in the Box), compatibility notices and the option pickers (for example the colors, each with its product page). A pre-order or a restocked console can show Currently Unavailable or Sign In to Buy: then purchasable is false. stock_status is the store's own code and can disagree with the page. The site shows no ratings or reviews, so rating and review_count are always null.

- Site: direct.playstation.com
- Address: `reduck/direct.playstation.com/get-product`
- Updated: 2026-12-24 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/direct.playstation.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/get-product
```

## Input

- `url` (string, required): The product page, for example https://direct.playstation.com/en-us/buy-accessories/dualsense-edge-wireless-controller, or its path (/en-us/buy-...). A url of a list_deals or search-products item fits.

## Output

- `url` (string, required): The product page read, without its query.
- `name` (string | null, required)
- `product_code` (string, required): The store's code of the product, as the add to cart of the store takes it.
- `requested_url` (string, required): The url given, as given.
- `deal` (object | null, optional): The reduction of the price. Null when the price is not reduced.
- `badge` (string | null, optional): The store's badge code of the product, for example DEAL or EXCLUSIVE. Null when it has none.
- `price` (number | null, optional): The price of today, in currency.
- `images` (array, optional): Every picture of the gallery, in its order, at full size.
- `rating` (null, optional): Always null: the site shows no ratings.
- `options` (array, optional): The option pickers of the page (for example Color or Edition), in the page order. Empty when there are none.
- `category` (string | null, optional): The main category, for example Accessories or Games.
- `currency` (string | null, optional): ISO 4217 code of price and list_price (USD).
- `delivery` (string | null, optional): Null: the product page shows no delivery line for the product.
- `sections` (array, optional): The bulleted sections of the page below the product, in the page order, for example Features and What's in the Box. Empty when the page has none.
- `ships_to` (string | null, optional): Null: the product page names no place of delivery. It is the US store, and has no place picker.
- `condition` (string | null, optional): The condition that the name of the product states, for example Certified Refurbished. Null when it states none, as for a new product.
- `image_url` (string | null, optional): The first picture of the gallery.
- `low_stock` (boolean | null, optional): True when the buy box shows Low stock. Null when the page has no buy box.
- `pre_order` (boolean | null, optional): True when the store sells the product as a pre-order (the page shows a PRE-ORDER badge). A pre-order can still be Currently Unavailable: read purchasable.
- `breadcrumb` (array, optional): The categories of the product, from the widest to the narrowest, for example ["Accessories", "PS5 Accessories"].
- `list_price` (number | null, optional): The regular price, in currency, when the price of today is reduced. Null otherwise.
- `description` (string | null, optional): The description of the product, complete, one line per paragraph. Null when the product has none.
- `purchasable` (boolean | null, optional): True only when the buy box offers Add to Cart to a shopper who is not signed in. False when it shows Currently Unavailable, Out of Stock, Coming Soon, Sign In to Buy or PS Plus Required. Null when the page has no buy box.
- `availability` (string | null, optional): The stock line of the buy box, in the page's words: Currently Unavailable, Out of Stock, Coming Soon or Low stock. Null when it shows only a button, as for a product in stock: read purchasable and button_label.
- `button_label` (string | null, optional): The label of the button of the buy box: Add to Cart, Sign In to Buy or PS Plus Required. Null when it shows no button.
- `release_date` (string | null, optional): Release date of the product, ISO 8601. Null when the store gives none.
- `review_count` (null, optional): Always null: the site shows no reviews.
- `stock_status` (string | null, optional): The store's stock code (inStock, lowStock, outOfStock). The page does not show it, and it can say inStock while the buy box shows Sign In to Buy or Currently Unavailable: availability and purchasable say what a shopper can do.
- `compatibility` (array, optional): The compatibility notices of the product.
- `login_required` (boolean | null, optional): True when the buy box shows Sign In to Buy: the store sells this product only to signed-in shoppers, and only they see whether they can add it to the cart. Null when the page has no buy box.
- `shipping_price` (number | null, optional): Null: the product page shows no delivery price.
- `legal_disclosure` (string | null, optional): The legal text of the product, one line per paragraph.
- `max_order_quantity` (integer | null, optional): The most units of the product one order can hold.

## FAQ

### What does "Get PlayStation Direct product" do?

Read one product page of PlayStation Direct (direct.playstation.com, US store): name, price and currency, regular price and deal dates when reduced, what the buy box shows (availability: its stock line, such as Currently Unavailable; button_label: Add to Cart or Sign In to Buy), the condition when the name states one, whether a shopper who is not signed in can add it to the cart (purchasable), pre-order and release date, gallery pictures, description, the bulleted sections of the page (for example Features and What's in the Box), compatibility notices and the option pickers (for example the colors, each with its product page). A pre-order or a restocked console can show Currently Unavailable or Sign In to Buy: then purchasable is false. stock_status is the store's own code and can disagree with the page. The site shows no ratings or reviews, so rating and review_count are always null.

### How do I automatically get PlayStation Direct product on direct.playstation.com?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/get-product

### Is there a direct.playstation.com API to get PlayStation Direct product?

You do not need one. "Get PlayStation Direct product" drives the real direct.playstation.com pages in a browser, so it works whether or not direct.playstation.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, deal, name, badge, price, images, rating, options, category, currency, delivery, sections, ships_to, condition, image_url, low_stock, pre_order, breadcrumb, list_price, description, purchasable, availability, button_label, product_code, release_date, review_count, stock_status, compatibility, requested_url, login_required, shipping_price, legal_disclosure, max_order_quantity.

### Do I need to be logged in to direct.playstation.com?

No. It only uses pages of direct.playstation.com that are reachable without signing in.

### Does it change anything on direct.playstation.com, or only read data?

It only reads. It looks things up on direct.playstation.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/direct.playstation.com/get-product
