# Get ASUS eShop product (EU)

Automatically get ASUS eShop product (EU) on estore.asus.com. Read one product page of the ASUS eShop of an EU country (estore.asus.com: nl, de, fr, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz, hu) from its URL, as returned by search-products or by the buy link of an asus.com product. Returns the exact configuration the page sells: product id, part number, full model name (for example H7606WX-SE003X), name, price and the higher price the page shows beside it (regular or recommended price) with the text the page shows, the saving, currency, the store's button (add to cart, or notify me when out of stock), the stock line when out of stock else the delivery line (cost and delay), the stock status the page declares, description, pictures and the specifications. A page that lets the shopper build a configuration returns every configuration it offers in variants, each with its part number, price, options and whether it can be bought, and the price of the configuration selected first. The store shows no rating, reviews or condition: those fields are null. A URL the store does not know is refused.

- Site: estore.asus.com
- Address: `reduck/estore.asus.com/get-product`
- Updated: 2026-12-10 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/estore.asus.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/estore.asus.com/get-product
```

## Input

- `url` (string, required): A product page of estore.asus.com, in one of its country stores (https://estore.asus.com/nl/…html), for example the url of a search-products item or the buy_url of an asus.com product.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `specs` (array, required)
- `images` (array, required)
- `country` (string, required)
- `options` (array, required): The options a shopper picks to build a configuration, with their values.
- `variants` (array, required)
- `sku` (string | null, optional): The ASUS part number (90NB17E1-M002N0), or the store's code of a page with several configurations (25398-NL-CNF).
- `price` (number | null, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line, with its cost and delay, for example Gratis verzending op alle artikelen / 2-3 Werkdagen.
- `condition` (string | null, optional)
- `vat_label` (string | null, optional)
- `buy_status` (string | null, optional): The store's button, for example Add to cart or Notify me, in the store's language.
- `list_price` (number | null, optional): The struck regular price, or the recommended price the page shows beside the price, when it is higher.
- `model_name` (string | null, optional): As the page writes it, for example H7606WX-SE003X. On a page with several configurations, the one of the configuration selected first.
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `part_number` (string | null, optional)
- `availability` (string | null, optional): The stock line the page shows when the product is out of stock, else its delivery line.
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional): As the page's product data declares it, for example InStock or OutOfStock.
- `discount_label` (string | null, optional): As the page writes it, for example Bespaar € 300,00.
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get ASUS eShop product (EU)" do?

Read one product page of the ASUS eShop of an EU country (estore.asus.com: nl, de, fr, it, es, be-nl, be-fr, pt, fi, pl, se, dk, cz, hu) from its URL, as returned by search-products or by the buy link of an asus.com product. Returns the exact configuration the page sells: product id, part number, full model name (for example H7606WX-SE003X), name, price and the higher price the page shows beside it (regular or recommended price) with the text the page shows, the saving, currency, the store's button (add to cart, or notify me when out of stock), the stock line when out of stock else the delivery line (cost and delay), the stock status the page declares, description, pictures and the specifications. A page that lets the shopper build a configuration returns every configuration it offers in variants, each with its part number, price, options and whether it can be bought, and the price of the configuration selected first. The store shows no rating, reviews or condition: those fields are null. A URL the store does not know is refused.

### How do I automatically get ASUS eShop product (EU) on estore.asus.com?

Ask an AI agent connected to Reduck to run reduck/estore.asus.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/estore.asus.com/get-product

### Is there a estore.asus.com API to get ASUS eShop product (EU)?

You do not need one. "Get ASUS eShop product (EU)" drives the real estore.asus.com pages in a browser, so it works whether or not estore.asus.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, price, specs, images, rating, country, options, currency, delivery, variants, condition, vat_label, buy_status, list_price, model_name, price_text, product_id, description, part_number, availability, review_count, stock_status, discount_label, shipping_price, list_price_text.

### Do I need to be logged in to estore.asus.com?

No. It only uses pages of estore.asus.com that are reachable without signing in.

### Does it change anything on estore.asus.com, or only read data?

It only reads. It looks things up on estore.asus.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/estore.asus.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/estore.asus.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/estore.asus.com/get-product
