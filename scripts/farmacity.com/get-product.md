# Get Farmacity product

Automatically get Farmacity product on farmacity.com. Read one product of Farmacity (farmacity.com), the Argentine pharmacy and beauty chain, from its link or its id: name, brand, barcode, price in Argentine pesos, the struck-through price when a discount lowers it, promotions in the site's words, interest-free installments, badges ("Requiere receta", "Solo retiro en tienda"…), stock, delivery line, pictures, rating with its breakdown, review count, the latest reviews (the first ones the page shows, 10 at most), every size or colour with its price and stock, category path, description and characteristics. price is what one unit costs: the saving of a multi-buy ("2x1", "3x2") is only in promotions, with the units to buy. A promotion whose label says "Tu Farmacity" is for members of that free programme, and its lower price is the one the site shows. A link with a skuId reads that size or colour; without it, the first one in stock, as the site selects it. A product out of stock has availability "Sin stock" and no price. The page gives the basket from which delivery is free, and no delivery price or place: shipping_price and ships_to are null. An unknown product fails with cause "not_found".

- Site: farmacity.com
- Address: `reduck/farmacity.com/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/farmacity.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/farmacity.com/get-product
```

## Input

- `id` (string, optional): Farmacity's product id (id of Search Farmacity products), for example 229982.
- `url` (string, optional): The product's link, as Search Farmacity products returns it, for example https://www.farmacity.com/shampoo-tio-nacho-aclarante-x-415-ml/p?skuId=229982. Give url or id.

## Output

- `id` (string, required)
- `sku` (string, required): The option (size, colour) that the price, the stock and the pictures are for.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of one unit. Null when the product is out of stock: its page then shows no price.
- `images` (array, required)
- `rating` (number | null, required): Out of 5. Null when no one rated the product.
- `currency` (string | null, required)
- `delivery` (string | null, required): The page's delivery line, with its condition. Null for a product with store pickup only or out of stock.
- `ships_to` (string | null, required): Null: the page names no place until the shopper gives a street address.
- `condition` (string | null, required)
- `availability` (string | null, required): "Sin stock", else the page's line on how to get the product ("Solo retiro en tienda", "Solo envío"), else its delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price, only the basket from which delivery is free.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `options` (array, optional)
- `reviews` (array, optional): The 10 latest at most, as the page shows them first.
- `variants` (array, optional): Every size or colour, with its own price and stock.
- `available` (boolean, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `promotions` (array, optional)
- `description` (string | null, optional)
- `installments` (object | null, optional): The longest interest-free plan the page offers.
- `rating_breakdown` (object | null, optional)

## FAQ

### What does "Get Farmacity product" do?

Read one product of Farmacity (farmacity.com), the Argentine pharmacy and beauty chain, from its link or its id: name, brand, barcode, price in Argentine pesos, the struck-through price when a discount lowers it, promotions in the site's words, interest-free installments, badges ("Requiere receta", "Solo retiro en tienda"…), stock, delivery line, pictures, rating with its breakdown, review count, the latest reviews (the first ones the page shows, 10 at most), every size or colour with its price and stock, category path, description and characteristics. price is what one unit costs: the saving of a multi-buy ("2x1", "3x2") is only in promotions, with the units to buy. A promotion whose label says "Tu Farmacity" is for members of that free programme, and its lower price is the one the site shows. A link with a skuId reads that size or colour; without it, the first one in stock, as the site selects it. A product out of stock has availability "Sin stock" and no price. The page gives the basket from which delivery is free, and no delivery price or place: shipping_price and ships_to are null. An unknown product fails with cause "not_found".

### How do I automatically get Farmacity product on farmacity.com?

Ask an AI agent connected to Reduck to run reduck/farmacity.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmacity.com/get-product

### Is there a farmacity.com API to get Farmacity product?

You do not need one. "Get Farmacity product" drives the real farmacity.com pages in a browser, so it works whether or not farmacity.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, sku, url, name, brand, price, badges, images, rating, seller, options, reviews, currency, delivery, ships_to, variants, available, condition, attributes, breadcrumb, list_price, promotions, description, availability, installments, review_count, shipping_price, rating_breakdown.

### Do I need to be logged in to farmacity.com?

No. It only uses pages of farmacity.com that are reachable without signing in.

### Does it change anything on farmacity.com, or only read data?

It only reads. It looks things up on farmacity.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/farmacity.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farmacity.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/farmacity.com/get-product
