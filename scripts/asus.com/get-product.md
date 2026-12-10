# Get ASUS US product

Automatically get ASUS US product on asus.com. Read one product page of the ASUS US site (www.asus.com/us) from its URL, as returned by search-products or list_deals: product id, name, model name, brand, description, breadcrumbs, ASUS Store price and regular price with the text the page shows, the saving, the buy status and store link, availability, every picture by colour, the page's tabs (overview, tech specs, support…), and the awards and video reviews the page shows. A product with no store price has price null. ROG product pages (rog.asus.com) are another site and are refused.

- Site: asus.com
- Address: `reduck/asus.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asus.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asus.com/get-product
```

## Input

- `url` (string, required): The product page URL on www.asus.com/us, for example the url of a search-products item. A tab of the page (techspec, gallery…) is read as its product.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `colors` (array, required)
- `images` (array, required)
- `product_id` (string, required)
- `awards_and_reviews` (array, required)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): ASUS Store price (starting at), null when the store shows none.
- `buy_url` (string | null, optional)
- `currency` (string | null, optional)
- `buy_status` (string | null, optional): The store's button, for example Buy or Notify me.
- `list_price` (number | null, optional): The struck price, when the store shows one above the price.
- `model_name` (string | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): As the page declares it, for example InStock.
- `price_wording` (string | null, optional)
- `discount_label` (string | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get ASUS US product" do?

Read one product page of the ASUS US site (www.asus.com/us) from its URL, as returned by search-products or list_deals: product id, name, model name, brand, description, breadcrumbs, ASUS Store price and regular price with the text the page shows, the saving, the buy status and store link, availability, every picture by colour, the page's tabs (overview, tech specs, support…), and the awards and video reviews the page shows. A product with no store price has price null. ROG product pages (rog.asus.com) are another site and are refused.

### How do I automatically get ASUS US product on asus.com?

Ask an AI agent connected to Reduck to run reduck/asus.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/get-product

### Is there a asus.com API to get ASUS US product?

You do not need one. "Get ASUS US product" drives the real asus.com pages in a browser, so it works whether or not asus.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, tabs, brand, price, colors, images, buy_url, currency, buy_status, list_price, model_name, price_text, product_id, breadcrumbs, description, availability, price_wording, discount_label, list_price_text, awards_and_reviews.

### Do I need to be logged in to asus.com?

No. It only uses pages of asus.com that are reachable without signing in.

### Does it change anything on asus.com, or only read data?

It only reads. It looks things up on asus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asus.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asus.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asus.com/get-product
