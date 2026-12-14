# Get Sceptre product

Automatically get Sceptre product on sceptre.com. Read one product of the Sceptre US store (a TV, monitor, sound bar or accessory) from its product id or its URL. Returns the model and model year, title, category, feature bullets, price in US dollars (and the price before a discount when the page shows one), the state of its cart button (Add to Cart, or a label such as Find it at your E-Tailers for products sold only through retailers) with the retailer links, the picture gallery and the key-feature pictures, every spec grouped as the Spec tab shows it, the average rating and review count, and the reviews the page shows (about 20, newest first); has_more_reviews says when the store has more. An unknown id is refused.

- Site: sceptre.com
- Address: `reduck/sceptre.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sceptre.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sceptre.com/get-product
```

## Input

- `product` (string, required): The product id (for example 1527, the id that search-products returns) or the URL of the product page on sceptre.com.

## Output

- `id` (string, required): Sceptre's product id.
- `url` (string, required): The product page.
- `model` (string, required): The model name, for example C345B-QUT168.
- `price` (number | null, required): The price the page shows, in US dollars. Null when it shows none.
- `specs` (array, required): The Spec tab, group by group (Display, Features, Inputs & Outputs, Dimensions...).
- `images` (array, required): Every picture of the gallery, at its largest size.
- `reviews` (array, required): The reviews the page shows, in page order.
- `currency` (string | null, required): ISO 4217 code of the prices: USD, null when there is no price.
- `requested` (string, required): The product id or URL passed in.
- `can_add_to_cart` (boolean, required): True when the page offers an enabled Add to Cart button.
- `has_more_reviews` (boolean, required): True when the store has more reviews than the page shows.
- `title` (string | null, optional): The product title under the model, for example 34" Ultrawide Curved Quad HD 180Hz Gaming Monitor.
- `rating` (number | null, optional): The average rating out of 5 of the Reviews tab. Null when the product has none.
- `image_url` (string | null, optional): The first picture of the gallery, at its largest size.
- `list_price` (number | null, optional): The struck price the page shows next to a reduced price. Null when the page shows no reduction.
- `model_year` (string | null, optional): The model year shown next to the model, for example 2025. Null when none.
- `price_text` (string | null, optional): The price as the page writes it, for example Price: $499.99.
- `cart_button` (string | null, optional): The label of the page's purchase button as the store writes it, for example Add to Cart, ReStock Soon, Out Of Stock or Find it at your E-Tailers.
- `availability` (string | null, optional): The availability line of the page as the store writes it, for example ReStock Soon. Null when the page shows none (products sold only through retailers).
- `review_count` (integer | null, optional): The number of reviews the Reviews tab states.
- `preorder_note` (string | null, optional): The pre-order note of the page, when it shows one.
- `shipping_note` (string | null, optional): The shipping wording next to the price, when the page shows one.
- `feature_images` (array, optional): The pictures of the Key Features tab.
- `retailer_links` (array, optional): Links to the other retailers the page sends buyers to (Amazon, Walmart). Empty when the page shows none.
- `feature_bullets` (array, optional): The bullets under the title.

## FAQ

### What does "Get Sceptre product" do?

Read one product of the Sceptre US store (a TV, monitor, sound bar or accessory) from its product id or its URL. Returns the model and model year, title, category, feature bullets, price in US dollars (and the price before a discount when the page shows one), the state of its cart button (Add to Cart, or a label such as Find it at your E-Tailers for products sold only through retailers) with the retailer links, the picture gallery and the key-feature pictures, every spec grouped as the Spec tab shows it, the average rating and review count, and the reviews the page shows (about 20, newest first); has_more_reviews says when the store has more. An unknown id is refused.

### How do I automatically get Sceptre product on sceptre.com?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/get-product

### Is there a sceptre.com API to get Sceptre product?

You do not need one. "Get Sceptre product" drives the real sceptre.com pages in a browser, so it works whether or not sceptre.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, model, price, specs, title, images, rating, reviews, currency, image_url, requested, list_price, model_year, price_text, cart_button, availability, review_count, preorder_note, shipping_note, feature_images, retailer_links, can_add_to_cart, feature_bullets, has_more_reviews.

### Do I need to be logged in to sceptre.com?

No. It only uses pages of sceptre.com that are reachable without signing in.

### Does it change anything on sceptre.com, or only read data?

It only reads. It looks things up on sceptre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sceptre.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sceptre.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sceptre.com/get-product
