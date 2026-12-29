# Get Alza.cz product

Automatically get Alza.cz product on alza.cz. Get the name, brand, price in Czech crowns, stock and rating of an Alza.cz product from its link.

- Site: alza.cz
- Address: `reduck/alza.cz/get-product`
- Updated: 2026-12-28 (v11)
- Author: Reduck AI (reduck)

## About

Use it to check a price or compare products on Alza.cz. You get the product's id, code, name, brand, price, availability, description, rating and main image. A link that is not an Alza product page, or a product page that no longer exists, fails with an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alza.cz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alza.cz/get-product
```

## Input

- `url` (string, required): Link of an Alza.cz product page, as Search Alza.cz products gives it, for example https://www.alza.cz/gp-nabijecka-baterii-recyko-b423-4-aa-recyko-2100-mah-d13308667.htm.
- `zipCode` (string, optional): A Czech postcode (PSČ), for example 602 00, to read the delivery date to that place as the page's delivery picker shows it. Omit it: the page then shows no delivery date.

## Output

- `url` (string, required)
- `code` (string | null, required): Alza product code.
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): Current price in Czech crowns, taxes included, without the coupon.
- `coupon` (string | null, required): What to do to pay less than price, and the price then, in the page's words: a discount code (Koupit s kódem VYPRODEJ30CZ 13 990,-), a cashback, a trade-in bonus or the AlzaPlus+ member price, with its condition. Several are separated by |. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The line of delivery to the address of zipCode, in the page's words, for example Středa 23.12. u Vás (PSČ 602 00, Brno, Zábrdovice). Null without a zipCode: the page then shows no delivery date.
- `ships_to` (string | null, required): The place the delivery line names, for example PSČ 602 00, Brno, Zábrdovice. Null without a zipCode: the page names no place.
- `condition` (string | null, required): The selected condition option of the page, for example Nový or Použitý. Null when the page offers none.
- `productId` (string, required)
- `list_price` (number | null, required): The earlier price struck through beside the price. Null: Alza strikes none, also on a reduced product (it shows a badge such as Super cena and the saving, Ušetříte 2 000,-).
- `description` (string | null, required)
- `availability` (string | null, required): The page's stock line, in its words, for example Skladem > 5 ks. Null when the site gave none.
- `review_count` (integer | null, required): The number of ratings shown beside the stars.
- `shipping_price` (number | null, required): Null: the page shows no price of delivery, only its date.
- `stock_status` (string | null, optional): The stock status the page declares in its data, for example InStock.

## FAQ

### What does "Get Alza.cz product" do?

Read an Alza.cz product page from its link: id, code, name, brand, price in Czech crowns, availability, description, rating and main image. A link that is not an Alza product page fails with an error; a product page that no longer exists fails with an error.

### How do I automatically get Alza.cz product on alza.cz?

Ask an AI agent connected to Reduck to run reduck/alza.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alza.cz/get-product

### Is there a alza.cz API to get Alza.cz product?

You do not need one. "Get Alza.cz product" drives the real alza.cz pages in a browser, so it works whether or not alza.cz offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, code, name, brand, price, coupon, images, rating, currency, delivery, ships_to, condition, productId, list_price, description, availability, review_count, stock_status, shipping_price.

### Do I need to be logged in to alza.cz?

No. It only uses pages of alza.cz that are reachable without signing in.

### Does it change anything on alza.cz, or only read data?

It only reads. It looks things up on alza.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alza.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alza.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alza.cz/get-product
