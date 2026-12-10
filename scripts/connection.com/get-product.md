# Get Connection.com product

Automatically get Connection.com product on connection.com. Read one Connection.com product page from its SKU (Item #, as search-products returns it) or its URL. Returns the name, manufacturer and manufacturer part number, Your Price, the struck-through price before a discount and the You Save text when shown, availability as the page writes it, the Overview description, the Specifications groups, and every picture of the product gallery (main first). Connection shows no ratings or reviews. An unknown SKU is refused.

- Site: connection.com
- Address: `reduck/connection.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/connection.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/connection.com/get-product
```

## Input

- `sku` (string, optional): Connection item number, e.g. 41808528 (search-products items[].sku).
- `url` (string, optional): A connection.com product URL (/product/<name>/<part>/<sku>). Give sku or url.

## Output

- `sku` (string, required): Connection item number (Item#).
- `url` (string, required): The product page read.
- `price` (object | null, required): Your Price of the Ordering Information box.
- `title` (string | null, required): Product name, the page heading.
- `images` (array, required): Every picture of the product gallery, full size, main first.
- `details` (object, required): The labelled values next to the name, label to value (Item#, MFG Part#, By).
- `savings` (string | null, required): The You Save text as the page writes it, e.g. "$10.00 (33%)", when shown.
- `image_url` (string | null, required): The main product picture, full size.
- `list_price` (object | null, required): The struck-through Price of the Ordering Information box, when the page shows one.
- `description` (string | null, required): The Overview text.
- `availability` (string | null, required): Stock status as the page writes it, e.g. In Stock.
- `manufacturer` (string | null, required): The By: value next to the name.
- `specifications` (array, required): The Specifications groups in page order.
- `mfr_part_number` (string | null, required): The MFG Part# value next to the name.

## FAQ

### What does "Get Connection.com product" do?

Read one Connection.com product page from its SKU (Item #, as search-products returns it) or its URL. Returns the name, manufacturer and manufacturer part number, Your Price, the struck-through price before a discount and the You Save text when shown, availability as the page writes it, the Overview description, the Specifications groups, and every picture of the product gallery (main first). Connection shows no ratings or reviews. An unknown SKU is refused.

### How do I automatically get Connection.com product on connection.com?

Ask an AI agent connected to Reduck to run reduck/connection.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/get-product

### Is there a connection.com API to get Connection.com product?

You do not need one. "Get Connection.com product" drives the real connection.com pages in a browser, so it works whether or not connection.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, price, title, images, details, savings, image_url, list_price, description, availability, manufacturer, specifications, mfr_part_number.

### Do I need to be logged in to connection.com?

No. It only uses pages of connection.com that are reachable without signing in.

### Does it change anything on connection.com, or only read data?

It only reads. It looks things up on connection.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/connection.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/connection.com/get-product
