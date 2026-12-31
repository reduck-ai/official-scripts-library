# Get a Canac product

Automatically get a Canac product on canac.ca. Read one product of Canac (canac.ca, hardware stores in Quebec, Canada) from its URL or its product code: name, brand, model, price in Canadian dollars with its unit, price before a discount, badges (special, flyer, clearance), pictures, stock and aisle at the store, stock at the nearest stores, delivery and pickup methods with their fee, options, description, specifications, documents and warranty. A product priced by the square foot also has that price in price_per_measure; price is then the price of the box. Canac hides some prices online: price is then null and price_text says so. zipCode sets the store that delivers to a Quebec postal code and gives the delivery to it; without it, the store is the one of the URL, else the one Canac picks for the browser. ships_to names the place. Canac shows no rating and no reviews. An unknown product fails with the cause not_found.

- Site: canac.ca
- Address: `reduck/canac.ca/get-product`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canac.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canac.ca/get-product
```

## Input

- `product` (string, required): The product's canac.ca URL, or its product code (the id of search-products), for example 115091.
- `zipCode` (string, optional): A Quebec postal code to deliver to, for example G1V 2M2. It also sets the store whose price and stock are read.
- `language` (string, optional): The language of the site. Default: the one of the URL, else French.

## Output

- `id` (string, required)
- `url` (string, required): The page of the product at the store read.
- `name` (string, required)
- `price` (number | null, required): The price to pay for one unit sold (price_unit). Null when the page shows no price, for example "Prix en magasin".
- `store` (object, required): The store whose price and stock are read.
- `coupon` (string | null, required): Null: Canac's product pages show no coupon.
- `images` (array, required)
- `rating` (number | null, required): Null: Canac shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery method of the page, or the first that serves zipCode, with its fee, in the page's words. Null when the product is not delivered, or not to zipCode.
- `ships_to` (string | null, required): The postal code the page delivers to, for example G1V 2M2, else the name of the store read, for example Lévis.
- `condition` (string | null, required): Null: Canac's pages state no condition.
- `list_price` (number | null, required): The price before the discount, struck through beside the price. Null when there is none.
- `availability` (string | null, required): The stock line of the store, in the page's words, for example "En magasin - 4 en inventaire".
- `review_count` (integer | null, required): Null: Canac shows no reviews.
- `shipping_price` (number | null, required): The fee of the delivery method in delivery. When its line says "ou +", the fee starts there and depends on the truck. Null when the page gives no fee, or no delivery.
- `aisle` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `badges` (array, optional): The badges of the product, for example Spécial, En circulaire, Liquidation or Fabriqué au Québec.
- `pickup` (string | null, optional): The pickup line of the page. Null when the product cannot be picked up from an online order.
- `weight` (string | null, optional)
- `barcode` (string | null, optional)
- `options` (array, optional): The choices of the page (a colour, a size). Empty when it has none.
- `warranty` (string | null, optional)
- `documents` (array, optional)
- `financing` (string | null, optional): The monthly payment from which the page offers financing with Affirm, for example "55 $". Null when it offers none.
- `promotion` (string | null, optional): The text of the Promotion block of the page. Null when there is none.
- `price_text` (string | null, optional): The words of the page for the price, for example "109,00 $" or "Prix en magasin".
- `price_unit` (string | null, optional): What the price is for, for example Chaque or Boîte.
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `stock_level` (integer | null, optional): The quantity at the store.
- `delivery_note` (string | null, optional): What the page says when Canac does not deliver to zipCode.
- `nearby_stores` (array, optional): The nearest stores with stock, which the page lists when the store has none.
- `specifications` (array, optional)
- `delivery_options` (array, optional)
- `price_per_measure` (object | null, optional): For a product sold by the box and priced by the square foot: the price per measure, which the page shows first. Null for the others.

## FAQ

### What does "Get a Canac product" do?

Read one product of Canac (canac.ca, hardware stores in Quebec, Canada) from its URL or its product code: name, brand, model, price in Canadian dollars with its unit, price before a discount, badges (special, flyer, clearance), pictures, stock and aisle at the store, stock at the nearest stores, delivery and pickup methods with their fee, options, description, specifications, documents and warranty. A product priced by the square foot also has that price in price_per_measure; price is then the price of the box. Canac hides some prices online: price is then null and price_text says so. zipCode sets the store that delivers to a Quebec postal code and gives the delivery to it; without it, the store is the one of the URL, else the one Canac picks for the browser. ships_to names the place. Canac shows no rating and no reviews. An unknown product fails with the cause not_found.

### How do I automatically get a Canac product on canac.ca?

Ask an AI agent connected to Reduck to run reduck/canac.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canac.ca/get-product

### Is there a canac.ca API to get a Canac product?

You do not need one. "Get a Canac product" drives the real canac.ca pages in a browser, so it works whether or not canac.ca offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode, language.

### What does it return?

It returns id, url, name, aisle, brand, model, price, store, badges, coupon, images, pickup, rating, weight, barcode, options, currency, delivery, ships_to, warranty, condition, documents, financing, promotion, list_price, price_text, price_unit, breadcrumbs, description, stock_level, availability, review_count, delivery_note, nearby_stores, shipping_price, specifications, delivery_options, price_per_measure.

### Do I need to be logged in to canac.ca?

No. It only uses pages of canac.ca that are reachable without signing in.

### Does it change anything on canac.ca, or only read data?

It only reads. It looks things up on canac.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canac.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canac.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canac.ca/get-product
