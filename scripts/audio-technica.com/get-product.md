# Get Audio-Technica US product

Automatically get Audio-Technica US product on audio-technica.com. Read one product of the Audio-Technica US store (audio-technica.com/en-us) from its page URL or its URL key (for example ath-m50x): SKU, name, subtitle, brand, price and price before discount in USD, sale label, availability, images, options (colors) with the SKU, price and availability of each, features, description, specifications, warranty, breadcrumb, and the reviews summary (average rating, review count, rating histogram, percent who recommend) with the first page of reviews the page shows. More reviews are paged by Get Audio-Technica product reviews. A URL that is not a product of the store is refused.

- Site: audio-technica.com
- Address: `reduck/audio-technica.com/get-product`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audio-technica.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/get-product
```

## Input

- `url` (string, required): The product page URL (https://www.audio-technica.com/en-us/ath-m50x), as search-products and list_deals return it, or its URL key (ath-m50x).

## Output

- `sku` (string, required): The SKU of the page. A product with options has the SKU of its parent; each option value has its own.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows now; for a product with options, the lowest (the page writes From). Null when the page shows no price.
- `images` (array, required): The pictures of the gallery at their largest size, in page order.
- `options` (array, required): The option pickers of the page (for example Color). Empty for a product without options.
- `reviews` (array, required): The reviews of the first page the page shows (up to 10), in its order (newest first).
- `currency` (string | null, required)
- `brand` (string | null, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when nobody rated it.
- `features` (array, optional): The bullet points of the Features section.
- `subtitle` (string | null, optional): The short line above the name, for example Professional Monitor Headphones.
- `warranty` (string | null, optional)
- `image_url` (string | null, optional)
- `breadcrumb` (array, optional)
- `deal_label` (string | null, optional): The badge of the page, in its words (for example Sale).
- `list_price` (number | null, optional): The struck-through regular price; null when the page shows none.
- `product_id` (string | null, optional): The store's internal product id.
- `description` (string | null, optional): The text of the Features section, as the page writes it.
- `price_label` (string | null, optional): The word before the price, as the page writes it (From for a product with options).
- `availability` (string | null, optional): The stock state the page declares (InStock, OutOfStock, PreOrder).
- `review_count` (integer | null, optional)
- `specifications` (array, optional)
- `rating_histogram` (object | null, optional): Number of ratings per star, for example {"5": 39}.
- `recommended_percent` (number | null, optional): The percent of reviewers who would recommend it.

## FAQ

### What does "Get Audio-Technica US product" do?

Read one product of the Audio-Technica US store (audio-technica.com/en-us) from its page URL or its URL key (for example ath-m50x): SKU, name, subtitle, brand, price and price before discount in USD, sale label, availability, images, options (colors) with the SKU, price and availability of each, features, description, specifications, warranty, breadcrumb, and the reviews summary (average rating, review count, rating histogram, percent who recommend) with the first page of reviews the page shows. More reviews are paged by Get Audio-Technica product reviews. A URL that is not a product of the store is refused.

### How do I automatically get Audio-Technica US product on audio-technica.com?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/get-product

### Is there a audio-technica.com API to get Audio-Technica US product?

You do not need one. "Get Audio-Technica US product" drives the real audio-technica.com pages in a browser, so it works whether or not audio-technica.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, brand, price, images, rating, options, reviews, currency, features, subtitle, warranty, image_url, breadcrumb, deal_label, list_price, product_id, description, price_label, availability, review_count, specifications, rating_histogram, recommended_percent.

### Do I need to be logged in to audio-technica.com?

No. It only uses pages of audio-technica.com that are reachable without signing in.

### Does it change anything on audio-technica.com, or only read data?

It only reads. It looks things up on audio-technica.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audio-technica.com/get-product
