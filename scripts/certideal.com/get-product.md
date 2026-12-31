# Get CertiDeal product

Automatically get CertiDeal product on certideal.com. Read one product of CertiDeal France (certideal.com), a shop of refurbished phones, laptops, tablets and accessories, from its link or its id. Returns the name, brand, price in euros, price before a discount, price when new, the promo codes that apply with their conditions, condition grade, shipping time, whether it can be bought now, pictures, description, services (warranty, return period), features, the options of the page (colour, storage, condition) and every variant with its own id, link, price, condition and shipping time. The site rates the shop and not its products: rating is null, and store_rating, store_review_count and store_reviews give what customers say of the shop. The site shows no delivery price before sign-in. A link that leads to no product, or to another product, fails with a user error.

- Site: certideal.com
- Address: `reduck/certideal.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/certideal.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/certideal.com/get-product
```

## Input

- `id` (string, optional): The product's id: the last number of its link.
- `url` (string, optional): The link of the product page, as Search CertiDeal products returns it. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): In euros, without the coupon.
- `coupon` (string | null, required): The promo codes of the shop that name this product or the whole site, with what they save and their conditions, in the site's words. Several are separated by |. Null when there is none.
- `images` (array, required)
- `rating` (number | null, required): Always null: the site rates the shop, not a product.
- `can_buy` (boolean, required): False when the page's buy button is switched off, because the product is sold out.
- `options` (array, required): The pickers of the page. variants gives the price of each combination.
- `savings` (string | null, required): What the page says the shopper saves against the price when new.
- `category` (string | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line of the page, in its words.
- `features` (array, required)
- `services` (array, required)
- `ships_to` (string | null, required): Always null: the page names no place. Its promise is for France.
- `variants` (array, required): Every combination that the pickers of the page offer, this one included. One can be sold out: read its own page for can_buy. Empty for a product with no option.
- `condition` (string | null, required): The grade as the site names it. Null for an accessory with no grade.
- `price_new` (number | null, required): The price of the product new, which the page shows struck through with the word neuf.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The price of the same offer that the page strikes through. Null when it strikes none.
- `promotions` (array, required): Every promo code the shop announces now, also those that do not apply to this product.
- `description` (string | null, required)
- `availability` (string | null, required): The shipping line of the page, for example Produit expédié sous 48h. The page keeps it on a product that is sold out: read can_buy.
- `review_count` (integer | null, required): Always null, as rating.
- `store_rating` (number | null, required): Out of 5, for the whole shop.
- `store_reviews` (array, required): The latest reviews of the shop that the page shows.
- `shipping_price` (number | null, required): Always null: the site shows no delivery price before sign-in.
- `store_review_count` (integer | null, required)

## FAQ

### What does "Get CertiDeal product" do?

Read one product of CertiDeal France (certideal.com), a shop of refurbished phones, laptops, tablets and accessories, from its link or its id. Returns the name, brand, price in euros, price before a discount, price when new, the promo codes that apply with their conditions, condition grade, shipping time, whether it can be bought now, pictures, description, services (warranty, return period), features, the options of the page (colour, storage, condition) and every variant with its own id, link, price, condition and shipping time. The site rates the shop and not its products: rating is null, and store_rating, store_review_count and store_reviews give what customers say of the shop. The site shows no delivery price before sign-in. A link that leads to no product, or to another product, fails with a user error.

### How do I automatically get CertiDeal product on certideal.com?

Ask an AI agent connected to Reduck to run reduck/certideal.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/certideal.com/get-product

### Is there a certideal.com API to get CertiDeal product?

You do not need one. "Get CertiDeal product" drives the real certideal.com pages in a browser, so it works whether or not certideal.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, coupon, images, rating, can_buy, options, savings, category, currency, delivery, features, services, ships_to, variants, condition, price_new, breadcrumb, list_price, promotions, description, availability, review_count, store_rating, store_reviews, shipping_price, store_review_count.

### Do I need to be logged in to certideal.com?

No. It only uses pages of certideal.com that are reachable without signing in.

### Does it change anything on certideal.com, or only read data?

It only reads. It looks things up on certideal.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/certideal.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/certideal.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/certideal.com/get-product
