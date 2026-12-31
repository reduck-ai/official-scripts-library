# Get Bang & Olufsen product

Automatically get Bang & Olufsen product on bang-olufsen.com. Read one product of the Bang & Olufsen online shop (bang-olufsen.com) from the link of its page, in the store the link names or in the one of another country. Returns its name, the variant shown, price and price before a discount with the page's own text, currency, pictures, stock line ("Low in stock", "Sold out online.", else the delivery line), delivery line and its cost, the offer the page shows (a gift with the purchase, a notice), summary, description, benefits, specifications, and every variant with its link, price and stock. A link with a variant reads that variant, else the one the page opens on. Products to compose (televisions, large speakers) have the price of the configuration the page opens on. A Reloved refurbished piece has its grade as condition, and a sold-out one has no price. The shop shows no ratings or reviews, so rating and review_count are null, and it has no postcode picker. A link to a product, a variant or a country that the shop does not have is refused.

- Site: bang-olufsen.com
- Address: `reduck/bang-olufsen.com/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bang-olufsen.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bang-olufsen.com/get-product
```

## Input

- `url` (string, required): The link of the product's page, as Search Bang & Olufsen products gives it, for example https://www.bang-olufsen.com/en/be/headphones/beoplay-h100?variant=beoplay-h100-navy.
- `country` (string, optional): Read the product in the store of this country, which is also the country of the delivery, in place of the one in the link: a two-letter code (FR, NL, GB, US…) of the site's country list, or INT for its international site.
- `language` (string, optional): The language of the page, in place of the one in the link.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Null when the page shows none: a product sold in stores only, or a sold-out Reloved piece.
- `coupon` (string | null, required): Null: the page shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The country the page names for its store.
- `variants` (array, required)
- `condition` (string | null, required): The grade of a Reloved refurbished piece ("Good"), or Reloved when the page selects none. Null for a new product.
- `list_price` (number | null, required)
- `availability` (string | null, required): The stock line of the page, else its delivery line. The page of a product in stock has no stock line.
- `review_count` (integer | null, required): Null: the shop shows no reviews.
- `shipping_price` (number | null, required): 0 when the page says that delivery is free. Null when it shows no delivery.
- `sku` (string | null, optional)
- `offer` (object | null, optional): The box above the price: a gift with the purchase, or a notice.
- `action` (string | null, optional): The words of the page's main button, for example Add to basket, Let me know or Compose yours. Null when only a visit to a store is offered.
- `badges` (array, optional)
- `summary` (string | null, optional)
- `variant` (string | null, optional): The variant the price, the stock and the pictures are for.
- `benefits` (array, optional)
- `category` (string | null, optional)
- `in_stock` (boolean | null, optional): From the shop's own stock count for this variant. Null for a product to compose, whose stock the page does not ask for.
- `price_note` (string | null, optional): The page's comment on the product, for example that the price is for one speaker.
- `price_text` (string | null, optional): The price as the page writes it, with what it is for ("/ set").
- `description` (string | null, optional)
- `specifications` (array, optional)
- `support_message` (string | null, optional): The notice of a Reloved piece, for example how a return works and its fee.

## FAQ

### What does "Get Bang & Olufsen product" do?

Read one product of the Bang & Olufsen online shop (bang-olufsen.com) from the link of its page, in the store the link names or in the one of another country. Returns its name, the variant shown, price and price before a discount with the page's own text, currency, pictures, stock line ("Low in stock", "Sold out online.", else the delivery line), delivery line and its cost, the offer the page shows (a gift with the purchase, a notice), summary, description, benefits, specifications, and every variant with its link, price and stock. A link with a variant reads that variant, else the one the page opens on. Products to compose (televisions, large speakers) have the price of the configuration the page opens on. A Reloved refurbished piece has its grade as condition, and a sold-out one has no price. The shop shows no ratings or reviews, so rating and review_count are null, and it has no postcode picker. A link to a product, a variant or a country that the shop does not have is refused.

### How do I automatically get Bang & Olufsen product on bang-olufsen.com?

Ask an AI agent connected to Reduck to run reduck/bang-olufsen.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bang-olufsen.com/get-product

### Is there a bang-olufsen.com API to get Bang & Olufsen product?

You do not need one. "Get Bang & Olufsen product" drives the real bang-olufsen.com pages in a browser, so it works whether or not bang-olufsen.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country, language.

### What does it return?

It returns sku, url, name, offer, price, action, badges, coupon, images, rating, summary, variant, benefits, category, currency, delivery, in_stock, ships_to, variants, condition, list_price, price_note, price_text, description, availability, review_count, shipping_price, specifications, support_message.

### Do I need to be logged in to bang-olufsen.com?

No. It only uses pages of bang-olufsen.com that are reachable without signing in.

### Does it change anything on bang-olufsen.com, or only read data?

It only reads. It looks things up on bang-olufsen.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bang-olufsen.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bang-olufsen.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bang-olufsen.com/get-product
