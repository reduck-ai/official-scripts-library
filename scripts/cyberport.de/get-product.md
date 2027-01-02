# Get cyberport.de product

Automatically get cyberport.de product on cyberport.de. Read one product of the cyberport.de shop (Germany) from its page link, as search-products returns it: article number, name, brand, price in euros and the struck-through UVP, pictures, online availability line ("Sofort verfügbar", "In 3 - 10 Tagen verfügbar"), shipping line ("zzgl. Versand ab 6,99 €"), rating and review count, the reviews the page shows, bullet points, the variants on offer (colour, storage) with their links, and the GTIN and maker part number. When the link leads to another product, the run fails and names it.

- Site: cyberport.de
- Address: `reduck/cyberport.de/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cyberport.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cyberport.de/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.cyberport.de/apple-und-zubehoer/apple-iphone/apple-iphone-17/apple/pdp/a415-1zt/apple-iphone-17-256gb-schwarz-mg6j4zd-a.html (the url of a search-products item).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): A discount the shopper gets by ticking a box in the price box, in the shop's words. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line under the price, e.g. "inkl. MwSt. zzgl. Versand ab 6,99 €".
- `ships_to` (string | null, required): Null: the page names no delivery place; its prices are for delivery in Germany.
- `condition` (string | null, required): Null: the page states no condition for a new product.
- `list_price` (number | null, required): The struck-through UVP the page shows. Null when it shows none.
- `availability` (string | null, required): The online availability line, as the page writes it.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page says shipping is free; null when it gives only a starting price ("ab 6,99 €").
- `mpn` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `reviews` (array, optional)
- `variants` (array, optional)
- `bullet_points` (array, optional)
- `discount_percent` (number | null, optional): The badge beside the UVP, e.g. 5 for "-5%".
- `availability_status` (string | null, optional): The shop's own code for it, e.g. AVAILABLE.

## FAQ

### What does "Get cyberport.de product" do?

Read one product of the cyberport.de shop (Germany) from its page link, as search-products returns it: article number, name, brand, price in euros and the struck-through UVP, pictures, online availability line ("Sofort verfügbar", "In 3 - 10 Tagen verfügbar"), shipping line ("zzgl. Versand ab 6,99 €"), rating and review count, the reviews the page shows, bullet points, the variants on offer (colour, storage) with their links, and the GTIN and maker part number. When the link leads to another product, the run fails and names it.

### How do I automatically get cyberport.de product on cyberport.de?

Ask an AI agent connected to Reduck to run reduck/cyberport.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyberport.de/get-product

### Is there a cyberport.de API to get cyberport.de product?

You do not need one. "Get cyberport.de product" drives the real cyberport.de pages in a browser, so it works whether or not cyberport.de offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, mpn, url, gtin, name, brand, price, coupon, images, rating, reviews, currency, delivery, ships_to, variants, condition, list_price, availability, review_count, bullet_points, shipping_price, discount_percent, availability_status.

### Do I need to be logged in to cyberport.de?

No. It only uses pages of cyberport.de that are reachable without signing in.

### Does it change anything on cyberport.de, or only read data?

It only reads. It looks things up on cyberport.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cyberport.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyberport.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cyberport.de/get-product
