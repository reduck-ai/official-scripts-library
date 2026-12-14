# Add a product to the Sklum cart

Automatically add a product to the Sklum cart on sklum.com. Add a Sklum France product to your cart, in the colour or finish you choose, and see the cart's subtotal in euros.

- Site: sklum.com
- Address: `reduck/sklum.com/add_to_cart`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to fill a Sklum cart for a later checkout. It adds 1 to 10 units, as a guest, and lines already in the cart stay. An unknown product or a missing variant choice fails and adds nothing. Nothing is paid or ordered. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sklum.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sklum.com/add_to_cart
```

## Input

- `product` (string, required): The product id (product_id from Search Sklum products or Get Sklum product) or a sklum.com/fr product link.
- `offer_id` (string, optional): The variant to add (offer_id from Get Sklum product). Not needed for a product with one variant, or a link that names one (?id_c=).
- `quantity` (integer, optional)

## Output

- `added` (integer, required)
- `offer_id` (string, required)
- `product_id` (string, required)
- `name` (string | null, optional)
- `seller` (string, optional)
- `item_id` (string, optional)
- `variant` (string | null, optional)
- `currency` (string, optional)
- `cart_count` (integer, optional)
- `unit_price` (number | null, optional)
- `review_hash` (string, optional)
- `cart_subtotal` (number, optional)
- `quantity_in_cart` (integer, optional)

## FAQ

### What does "Add a product to the Sklum cart" do?

Add a Sklum France (sklum.com/fr) product to the cart of this browser, with a quantity from 1 to 10, as the product page's add to cart button does. Give the product id or link and, for a product with several variants (colours, finishes), the offer_id of one (from Get Sklum product); a link with ?id_c= names the variant itself. Returns the product id, offer id, name, variant, seller (Sklum), the units added and now in the cart, the line's item_id and review_hash for Remove a product from the Sklum cart, and the cart's count and subtotal in euros. Works as a guest, with no account: lines already in the cart stay. An unknown product, a variant the product does not have, a missing offer_id for a product with several variants, and an add the site refuses fail with an error, and nothing is added. Nothing is paid or ordered.

### How do I automatically add a product to the Sklum cart on sklum.com?

Ask an AI agent connected to Reduck to run reduck/sklum.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/add_to_cart

### Is there a sklum.com API to add a product to the Sklum cart?

You do not need one. "Add a product to the Sklum cart" drives the real sklum.com pages in a browser, so it works whether or not sklum.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: offer_id, quantity.

### What does it return?

It returns name, added, seller, item_id, variant, currency, offer_id, cart_count, product_id, unit_price, review_hash, cart_subtotal, quantity_in_cart.

### Do I need to be logged in to sklum.com?

No. It only uses pages of sklum.com that are reachable without signing in.

### Does it change anything on sklum.com, or only read data?

It makes changes on sklum.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sklum.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sklum.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sklum.com/add_to_cart
