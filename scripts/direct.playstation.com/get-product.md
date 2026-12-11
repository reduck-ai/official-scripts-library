# Get PlayStation Direct product

Automatically get PlayStation Direct product on direct.playstation.com. Read one product page of PlayStation Direct (direct.playstation.com, US store): name, price and currency, regular price and deal dates when reduced, what the buy box shows (availability in the page's words: Currently Unavailable, Sign In to Buy, Add to Cart), whether a shopper who is not signed in can add it to the cart (purchasable), pre-order and release date, gallery pictures, description, the bulleted sections of the page (for example Features and What's in the Box), compatibility notices and the option pickers (for example the colors, each with its product page). A pre-order or a restocked console can show Currently Unavailable or Sign In to Buy: then purchasable is false. stock_status is the store's own code and can disagree with the page. The site shows no ratings or reviews, so rating and review_count are always null.

- Site: direct.playstation.com
- Address: `reduck/direct.playstation.com/get-product`
- Updated: 2026-12-10 (v2)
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
- `deal` (object | null, required): The reduction of the price. Null when the price is not reduced.
- `name` (string | null, required)
- `badge` (string | null, required): The store's badge code of the product, for example DEAL or EXCLUSIVE. Null when it has none.
- `price` (number | null, required): The price of today, in currency.
- `images` (array, required): Every picture of the gallery, in its order, at full size.
- `rating` (null, required): Always null: the site shows no ratings.
- `options` (array, required): The option pickers of the page (for example Color or Edition), in the page order. Empty when there are none.
- `category` (string | null, required): The main category, for example Accessories or Games.
- `currency` (string | null, required): ISO 4217 code of price and list_price (USD).
- `sections` (array, required): The bulleted sections of the page below the product, in the page order, for example Features and What's in the Box. Empty when the page has none.
- `image_url` (string | null, required): The first picture of the gallery.
- `low_stock` (boolean | null, required): True when the buy box shows Low stock. Null when the page has no buy box.
- `pre_order` (boolean | null, required): True when the store sells the product as a pre-order (the page shows a PRE-ORDER badge). A pre-order can still be Currently Unavailable: read purchasable.
- `breadcrumb` (array, required): The categories of the product, from the widest to the narrowest, for example ["Accessories", "PS5 Accessories"].
- `list_price` (number | null, required): The regular price, in currency, when the price of today is reduced. Null otherwise.
- `description` (string | null, required): The description of the product, complete, one line per paragraph. Null when the product has none.
- `purchasable` (boolean | null, required): True only when the buy box offers Add to Cart to a shopper who is not signed in. False when it shows Currently Unavailable, Out of Stock, Coming Soon, Sign In to Buy or PS Plus Required. Null when the page has no buy box.
- `availability` (string | null, required): What the buy box of the page shows, in the page's words: its stock line (Currently Unavailable, Out of Stock, Coming Soon, Low stock), else the label of its button (Add to Cart, Sign In to Buy, PS Plus Required). Null when the page has no buy box.
- `product_code` (string, required): The store's code of the product, as the add to cart of the store takes it.
- `release_date` (string | null, required): Release date of the product, ISO 8601. Null when the store gives none.
- `review_count` (null, required): Always null: the site shows no reviews.
- `stock_status` (string | null, required): The store's stock code (inStock, lowStock, outOfStock). The page does not show it, and it can say inStock while the buy box shows Sign In to Buy or Currently Unavailable: availability and purchasable say what a shopper can do.
- `compatibility` (array, required): The compatibility notices of the product.
- `requested_url` (string, required): The url given, as given.
- `login_required` (boolean | null, required): True when the buy box shows Sign In to Buy: the store sells this product only to signed-in shoppers, and only they see whether they can add it to the cart. Null when the page has no buy box.
- `legal_disclosure` (string | null, required): The legal text of the product, one line per paragraph.
- `max_order_quantity` (integer | null, required): The most units of the product one order can hold.

## FAQ

### What does "Get PlayStation Direct product" do?

Read one product page of PlayStation Direct (direct.playstation.com, US store): name, price and currency, regular price and deal dates when reduced, what the buy box shows (availability in the page's words: Currently Unavailable, Sign In to Buy, Add to Cart), whether a shopper who is not signed in can add it to the cart (purchasable), pre-order and release date, gallery pictures, description, the bulleted sections of the page (for example Features and What's in the Box), compatibility notices and the option pickers (for example the colors, each with its product page). A pre-order or a restocked console can show Currently Unavailable or Sign In to Buy: then purchasable is false. stock_status is the store's own code and can disagree with the page. The site shows no ratings or reviews, so rating and review_count are always null.

### How do I automatically get PlayStation Direct product on direct.playstation.com?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/get-product

### Is there a direct.playstation.com API to get PlayStation Direct product?

You do not need one. "Get PlayStation Direct product" drives the real direct.playstation.com pages in a browser, so it works whether or not direct.playstation.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, deal, name, badge, price, images, rating, options, category, currency, sections, image_url, low_stock, pre_order, breadcrumb, list_price, description, purchasable, availability, product_code, release_date, review_count, stock_status, compatibility, requested_url, login_required, legal_disclosure, max_order_quantity.

### Do I need to be logged in to direct.playstation.com?

No. It only uses pages of direct.playstation.com that are reachable without signing in.

### Does it change anything on direct.playstation.com, or only read data?

It only reads. It looks things up on direct.playstation.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/direct.playstation.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/direct.playstation.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/direct.playstation.com/get-product
