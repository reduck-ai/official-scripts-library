# List Barcodes Inc deals

Automatically list Barcodes Inc deals on barcodesinc.com. List the products that barcodesinc.com sells below the price it strikes through, one category at a time. The shop has no sale page and no filter for reduced products: for many brands it strikes the minimum advertised price and gives its own lower price in the cart. Each call reads 100 products of a category and returns those with a struck price: name, part number, link, price, struck price, currency, picture and stock line. Pass an id of tabs as tab to read another category, and next_cursor back as cursor for the next 100 products; it is null at the end. A call can return no deal and still have a next_cursor. promotions gives the sales and coupon offers that the shop announces on top of its pages, with their link.

- Site: barcodesinc.com
- Address: `reduck/barcodesinc.com/list_deals`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barcodesinc.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barcodesinc.com/list_deals
```

## Input

- `tab` (string, optional): The category to read, by its id from tabs, for example barcode-printers.
- `sort` (string, optional): Order of the products in the category. Default: the order of the shop, most popular first.
- `cursor` (integer, optional): next_cursor of the previous call; 1 for the first.
- `currency` (string, optional): Currency of the prices, as the shop's flag menu sets it.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array | null, required): The top categories of the shop's home page. Null when this run could not read them.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `heading` (string | null, optional)
- `promotions` (array, optional)
- `products_read` (integer, optional): The products of the category that this call read, with or without a deal.
- `total_products` (integer | null, optional)

## FAQ

### What does "List Barcodes Inc deals" do?

List the products that barcodesinc.com sells below the price it strikes through, one category at a time. The shop has no sale page and no filter for reduced products: for many brands it strikes the minimum advertised price and gives its own lower price in the cart. Each call reads 100 products of a category and returns those with a struck price: name, part number, link, price, struck price, currency, picture and stock line. Pass an id of tabs as tab to read another category, and next_cursor back as cursor for the next 100 products; it is null at the end. A call can return no deal and still have a next_cursor. promotions gives the sales and coupon offers that the shop announces on top of its pages, with their link.

### How do I automatically list Barcodes Inc deals on barcodesinc.com?

Ask an AI agent connected to Reduck to run reduck/barcodesinc.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barcodesinc.com/list_deals

### Is there a barcodesinc.com API to list Barcodes Inc deals?

You do not need one. "List Barcodes Inc deals" drives the real barcodesinc.com pages in a browser, so it works whether or not barcodesinc.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, currency.

### What does it return?

It returns tab, url, tabs, deals, heading, promotions, next_cursor, products_read, total_products.

### Do I need to be logged in to barcodesinc.com?

No. It only uses pages of barcodesinc.com that are reachable without signing in.

### Does it change anything on barcodesinc.com, or only read data?

It only reads. It looks things up on barcodesinc.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barcodesinc.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barcodesinc.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barcodesinc.com/list_deals
