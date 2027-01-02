# Get Decathlon product

Automatically get Decathlon product on decathlon.fr. Get a Decathlon.fr product's details, prices and sizes from its link.

- Site: decathlon.fr
- Address: `reduck/decathlon.fr/get-product`
- Updated: 2026-12-28 (v14)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy. You get the title, brand, description, rating, images, and each size of the color shown with its price in euros, seller and whether it can be bought. It also lists the other colors with their links. The size id goes into the Add Decathlon product to cart script. A link that is not a Decathlon product page fails. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.fr/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.fr/p/...), as returned by Search Decathlon products.
- `zipCode` (string, optional): A French postcode (5 digits, such as 69002) to read the delivery line for, as the page's postcode picker sets it. Without it, the page's delivery line is for no postcode and ships_to is null.

## Output

- `url` (string, required): The product page link, without its query: the form this script takes.
- `name` (string | null, required): The product name, as the page writes it.
- `price` (number | null, required): The price the page shows first, in euros, without the coupon: that of the first size of the color the link opens (the price of each size is in variants). Null when no size has a price.
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, in the page's words, with its dates when shown: type a code (-10% avec le code 2027), buy several (10% de réduction pour 2 achetées) or buy a larger quantity (10 pour 51,90 €, the total for 10). Several are separated by a semicolon. Null when the page shows none.
- `images` (array, required): Every picture of the color the link opens, main one first.
- `rating` (number | null, required): Average stars out of 5, null when no one rated it.
- `currency` (string | null, required): The currency of price, as a code: EUR. Null when price is null.
- `ships_to` (string | null, required): The postcode the home delivery line names (69002), as the page writes it: every field is as the page shows it for that place. Null when the page names none (no zipCode given): its delivery is then one promise for France.
- `variants` (array, required): The sizes of the color the link opens, in the page's order.
- `condition` (string | null, required): The condition the page shows, in French: Seconde vie for a used or refurbished product. Null when it shows none, as for a new product.
- `list_price` (number | null, required): The price before the discount that the page strikes through beside price (Prix initial), in euros, for the same size. Null when the page strikes none.
- `availability` (string | null, required): What the page shows about stock, in French: its stock sticker (Dernières quantités), else its first delivery or pickup line, mode and status as written (Livraison à domicile : Recevez-le à partir du mer. 9 déc.). Null when it draws neither. Never a button's words.
- `review_count` (integer | null, required): Number of reviews shown beside the rating, null when the page shows none.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color the link opens.
- `badges` (array, optional): Every sticker above the name, as written (Dernières quantités, Prix en baisse, Offre panoplie), the coupon included.
- `delivery` (array, optional): Every delivery line of the buy box, as Decathlon writes it: the mode (Livraison à domicile, Retrait en magasin) and its status (Recevez-le à partir du ..., Indisponible), empty when the page gives no status.
- `model_id` (string | null, optional)
- `description` (string | null, optional)
- `other_colors` (array, optional)
- `item_group_id` (string | null, optional)
- `shipping_price` (number | null, optional): 0 when the page says that home delivery is free (Livr. à domicile offerte). Null otherwise: the page then only says that delivery fees can be added, with no amount.

## FAQ

### What does "Get Decathlon product" do?

Fetch one Decathlon.fr product page from its link (as returned by Search Decathlon products). Returns the name, brand, description, rating and review count, the color the link opens, the price the page shows first (that of the first size) in euros, the coupon (what to do to pay less: a promo code, several units or a lot, with the price of each quantity), the badges, every picture of that color, the stock, delivery and pickup lines of the page, and the sizes of that color: each with its sku id (the id that Add Decathlon product to cart takes), offer id, price and struck-through list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. Pass zipCode (a French postcode) to read the delivery lines for that place, as the page's postcode picker sets it: ships_to then names it; without it, ships_to is null. A postcode the picker does not know, and a link that is not a Decathlon product page, fail with an error that says so.

### How do I automatically get Decathlon product on decathlon.fr?

Ask an AI agent connected to Reduck to run reduck/decathlon.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.fr/get-product

### Is there a decathlon.fr API to get Decathlon product?

You do not need one. "Get Decathlon product" drives the real decathlon.fr pages in a browser, so it works whether or not decathlon.fr offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, badges, coupon, images, rating, currency, delivery, model_id, ships_to, variants, condition, list_price, description, availability, other_colors, review_count, item_group_id, shipping_price.

### Do I need to be logged in to decathlon.fr?

No. It only uses pages of decathlon.fr that are reachable without signing in.

### Does it change anything on decathlon.fr, or only read data?

It only reads. It looks things up on decathlon.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.fr/get-product
