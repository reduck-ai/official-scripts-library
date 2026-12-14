# Get Sklum product

Automatically get Sklum product on sklum.com. Get the details of a Sklum France product, with each variant's price in euros and its stock.

- Site: sklum.com
- Address: `reduck/sklum.com/get-product`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Give it the product id or link. You get the name, collection, category, description, materials, dimensions, image, and every variant with its price, stock and shipping text. Use a variant's id to add it to the cart. An id Sklum does not sell gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sklum.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sklum.com/get-product
```

## Input

- `product` (string, required): The product id (product_id from Search Sklum products, e.g. 191888) or a sklum.com/fr product link.

## Output

- `price` (number | null, required): Null: the page shows no price for the product as a whole.
- `variants` (array, required)
- `product_id` (string, required)
- `url` (string, optional)
- `name` (string | null, optional)
- `images` (array, optional)
- `category` (string | null, optional)
- `currency` (string, optional)
- `collection` (string | null, optional)
- `dimensions` (object, optional)
- `properties` (object, optional)
- `description` (string | null, optional)
- `variant_kind` (string | null, optional): What the variants differ in, as the site names it (Couleur, Texture, ...).
- `selected_offer_id` (string | null, optional)

## FAQ

### What does "Get Sklum product" do?

Get one product of the Sklum France store (sklum.com/fr) from its product id or product link: name, collection, category, description, the product's properties (materials, weight, assembly and more) and dimensions as the page lists them, image, what its variants differ in (colour, texture, finish), and every variant with its offer_id (for Add a product to the Sklum cart), name, price and list price in euros, whether it is in stock and the site's shipping text. selected_offer_id is the variant a link names (?id_c=). Sklum is the only seller, so there is no offers script. An id Sklum does not sell, or a link to a variant the product does not have, is refused with an error that says so.

### How do I automatically get Sklum product on sklum.com?

Ask an AI agent connected to Reduck to run reduck/sklum.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/get-product

### Is there a sklum.com API to get Sklum product?

You do not need one. "Get Sklum product" drives the real sklum.com pages in a browser, so it works whether or not sklum.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, price, images, category, currency, variants, collection, dimensions, product_id, properties, description, variant_kind, selected_offer_id.

### Do I need to be logged in to sklum.com?

No. It only uses pages of sklum.com that are reachable without signing in.

### Does it change anything on sklum.com, or only read data?

It only reads. It looks things up on sklum.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sklum.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sklum.com/get-product
