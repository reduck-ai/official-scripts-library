# Get Ochsner Sport product

Automatically get Ochsner Sport product on ochsnersport.ch. Get one Ochsner Sport product: price in Swiss francs, materials, features, and every size with its stock.

- Site: ochsnersport.ch
- Address: `reduck/ochsnersport.ch/get-product`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy on ochsnersport.ch. You get the brand, color, rating, sports, care advice and images, and for each size its price and units in stock. An unknown product fails with an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ochsnersport.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/get-product
```

## Input

- `product` (string, required): The product id (product_id from Search Ochsner Sport products, e.g. 67556) or an ochsnersport.ch product link (/p/...-67556).

## Output

- `url` (string, required)
- `variants` (array, required)
- `product_id` (string, required)
- `care` (array, optional)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `price` (number | null, optional)
- `gender` (array, optional)
- `images` (array, optional)
- `is_new` (boolean, optional)
- `rating` (number | null, optional)
- `season` (string | null, optional)
- `sports` (array, optional)
- `currency` (string, optional)
- `features` (array, optional)
- `in_stock` (boolean, optional)
- `material` (array, optional)
- `image_url` (string | null, optional)
- `max_price` (number | null, optional)
- `list_price` (number | null, optional)
- `product_type` (string | null, optional)
- `article_number` (string | null, optional)
- `manufacturer_color` (string | null, optional)

## FAQ

### What does "Get Ochsner Sport product" do?

Get one product of the Ochsner Sport Swiss sports store (ochsnersport.ch) from its product id or product link: name, brand, color and the manufacturer's color, product type, price range and price before a reduction in Swiss francs, rating, whether it is in stock or new, article number, gender, sports, materials, features, care advice, season, images, and every size with its id, label, barcode number, price, units in stock and whether it can be ordered. Ochsner Sport is the only seller, so there is no offers script. An id or link the store does not know fails with an error that says so.

### How do I automatically get Ochsner Sport product on ochsnersport.ch?

Ask an AI agent connected to Reduck to run reduck/ochsnersport.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/get-product

### Is there a ochsnersport.ch API to get Ochsner Sport product?

You do not need one. "Get Ochsner Sport product" drives the real ochsnersport.ch pages in a browser, so it works whether or not ochsnersport.ch offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, care, name, brand, color, price, gender, images, is_new, rating, season, sports, currency, features, in_stock, material, variants, image_url, max_price, list_price, product_id, product_type, article_number, manufacturer_color.

### Do I need to be logged in to ochsnersport.ch?

No. It only uses pages of ochsnersport.ch that are reachable without signing in.

### Does it change anything on ochsnersport.ch, or only read data?

It only reads. It looks things up on ochsnersport.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ochsnersport.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ochsnersport.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ochsnersport.ch/get-product
