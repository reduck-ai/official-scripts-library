# Get Dia Argentina product

Automatically get Dia Argentina product on diaonline.supermercadosdia.com.ar. Read one product of Dia Online (diaonline.supermercadosdia.com.ar), the online shop of the Dia supermarkets in Argentina, from its link or its id: name, brand, barcode, price in Argentine pesos, the struck-through price and percentage when it is reduced, multi-buy promotions in the site's words, badges, price per litre or kilo, price without national taxes, seller, pictures, category path and description. price is what the site shows for one unit: the lower price of a multi-buy ("2x1", "Llevando 2 a $1.699/u") is only in promotions, and members_only is true when the price shown is the one of the free ClubDia programme. A product out of stock has a null price and available false. Prices are those of a visitor who is not signed in; a delivery address can only be chosen in an account. The page shows no stock line, rating, review or delivery line, so those fields are null. An unknown id or link fails with cause "not_found".

- Site: diaonline.supermercadosdia.com.ar
- Address: `reduck/diaonline.supermercadosdia.com.ar/get-product`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/diaonline.supermercadosdia.com.ar/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/diaonline.supermercadosdia.com.ar/get-product
```

## Input

- `id` (string, optional): Dia's product id, for example 297590 (id of Search Dia Argentina products).
- `url` (string, optional): The product's link, as Search Dia Argentina products returns it, for example https://diaonline.supermercadosdia.com.ar/leche-entera-dia-larga-vida-1-lt-608/p. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): What the page shows for one unit. Null when it is out of stock: its page then shows no price.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): Null: the page draws no stock line; available says whether it can be ordered.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `discount` (string | null, optional)
- `available` (boolean, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price. Null when the product is not reduced.
- `promotions` (array, optional): The multi-buy promotions, in the site's words.
- `description` (string | null, optional)
- `members_only` (boolean, optional): True when the price shown is the one of the free ClubDia programme.
- `reference_unit` (string | null, optional)
- `reference_price` (number | null, optional): The price per reference_unit that the page shows, from the price before the discount.
- `price_without_taxes` (number | null, optional): As the page shows it, from the price before the discount.

## FAQ

### What does "Get Dia Argentina product" do?

Read one product of Dia Online (diaonline.supermercadosdia.com.ar), the online shop of the Dia supermarkets in Argentina, from its link or its id: name, brand, barcode, price in Argentine pesos, the struck-through price and percentage when it is reduced, multi-buy promotions in the site's words, badges, price per litre or kilo, price without national taxes, seller, pictures, category path and description. price is what the site shows for one unit: the lower price of a multi-buy ("2x1", "Llevando 2 a $1.699/u") is only in promotions, and members_only is true when the price shown is the one of the free ClubDia programme. A product out of stock has a null price and available false. Prices are those of a visitor who is not signed in; a delivery address can only be chosen in an account. The page shows no stock line, rating, review or delivery line, so those fields are null. An unknown id or link fails with cause "not_found".

### How do I automatically get Dia Argentina product on diaonline.supermercadosdia.com.ar?

Ask an AI agent connected to Reduck to run reduck/diaonline.supermercadosdia.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diaonline.supermercadosdia.com.ar/get-product

### Is there a diaonline.supermercadosdia.com.ar API to get Dia Argentina product?

You do not need one. "Get Dia Argentina product" drives the real diaonline.supermercadosdia.com.ar pages in a browser, so it works whether or not diaonline.supermercadosdia.com.ar offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, ean, url, name, brand, price, badges, images, rating, seller, category, currency, delivery, discount, ships_to, available, condition, breadcrumb, list_price, promotions, description, availability, members_only, review_count, reference_unit, shipping_price, reference_price, price_without_taxes.

### Do I need to be logged in to diaonline.supermercadosdia.com.ar?

No. It only uses pages of diaonline.supermercadosdia.com.ar that are reachable without signing in.

### Does it change anything on diaonline.supermercadosdia.com.ar, or only read data?

It only reads. It looks things up on diaonline.supermercadosdia.com.ar and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/diaonline.supermercadosdia.com.ar/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/diaonline.supermercadosdia.com.ar/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/diaonline.supermercadosdia.com.ar/get-product
