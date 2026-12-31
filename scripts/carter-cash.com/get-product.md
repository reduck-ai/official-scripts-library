# Get Carter-Cash product

Automatically get Carter-Cash product on carter-cash.com. Read one Carter-Cash (carter-cash.com, France) product page from its URL, as search-products returns it: name, reference (SKU), price in euros, the refundable deposit of a part (consigne) and the price with it, pictures, brand, rating, review count and the latest reviews, characteristics, the price of tyre mounting, the voucher offer the page puts on the product, the pickup-in-store line and the delivery line with its date. With a French postcode, the nearest store is set: ships_to names it, and the pickup line is for it. A link to a product that no longer exists, or a postcode the site does not know, fails with cause "not_found".

- Site: carter-cash.com
- Address: `reduck/carter-cash.com/get-product`
- Updated: 2026-12-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carter-cash.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carter-cash.com/get-product
```

## Input

- `url` (string, required): The product page URL, as search-products returns it (https://www.carter-cash.com/pieces-auto/p/.../1000030319 or https://www.carter-cash.com/pneus/p/...).
- `zipCode` (string, optional): A French postcode, for example 69003. The store nearest to it is set, as in the site's store picker: the pickup line is for that store, and ships_to names it. Without it, no store is set.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price shown, without the refundable deposit when there is one.
- `coupon` (string | null, required): Null: a product page shows no coupon. A voucher for a later purchase is in offer.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line with its date, as the page writes it ("Disponible en livraison Dès le 23/12/2026").
- `ships_to` (string | null, required): The Carter-Cash store the page names, whose stock and pickup date it shows. Null when no store is set.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The struck-through price beside price. Null when none is shown.
- `availability` (string | null, required): The pickup-in-store line when the product can be picked up ("En stock - Retrait gratuit en 1h"), else the delivery line, else the store's line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price before the cart.
- `id` (string, optional)
- `badge` (string | null, optional): The label above the price, for example "Exclusivité web".
- `brand` (string | null, optional)
- `offer` (string | null, optional): The offer whose sticker the page puts on the product, in the words of the site's banner, for example a voucher for a later purchase. It does not lower price.
- `stock` (string | null, optional): The page's stock state from its own data, for example InStock or OutOfStock.
- `pickup` (string | null, optional)
- `deposit` (number | null, optional): Paid on top of price, and given back when the old part is returned.
- `reviews` (array, optional): The latest reviews, 20 at most. review_count gives the total.
- `mounting` (string | null, optional): The optional mounting service of a tyre with its price, for example "Montage/équilibrage/valvage sans rdv 9.90 € (par pneu)".
- `offer_url` (string | null, optional)
- `reference` (string | null, optional)
- `price_note` (string | null, optional): For example "Prix unitaire dont eco participation incluse".
- `description` (string | null, optional)
- `deposit_note` (string | null, optional): The deposit line, for example "75,90 € à l'achat dont 18,00 € de consigne".
- `pickup_detail` (string | null, optional)
- `characteristics` (array, optional)
- `price_with_deposit` (number | null, optional): What is paid at purchase when a deposit applies.

## FAQ

### What does "Get Carter-Cash product" do?

Read one Carter-Cash (carter-cash.com, France) product page from its URL, as search-products returns it: name, reference (SKU), price in euros, the refundable deposit of a part (consigne) and the price with it, pictures, brand, rating, review count and the latest reviews, characteristics, the price of tyre mounting, the voucher offer the page puts on the product, the pickup-in-store line and the delivery line with its date. With a French postcode, the nearest store is set: ships_to names it, and the pickup line is for it. A link to a product that no longer exists, or a postcode the site does not know, fails with cause "not_found".

### How do I automatically get Carter-Cash product on carter-cash.com?

Ask an AI agent connected to Reduck to run reduck/carter-cash.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carter-cash.com/get-product

### Is there a carter-cash.com API to get Carter-Cash product?

You do not need one. "Get Carter-Cash product" drives the real carter-cash.com pages in a browser, so it works whether or not carter-cash.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, url, name, badge, brand, offer, price, stock, coupon, images, pickup, rating, deposit, reviews, currency, delivery, mounting, ships_to, condition, offer_url, reference, list_price, price_note, description, availability, deposit_note, review_count, pickup_detail, shipping_price, characteristics, price_with_deposit.

### Do I need to be logged in to carter-cash.com?

No. It only uses pages of carter-cash.com that are reachable without signing in.

### Does it change anything on carter-cash.com, or only read data?

It only reads. It looks things up on carter-cash.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carter-cash.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carter-cash.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carter-cash.com/get-product
