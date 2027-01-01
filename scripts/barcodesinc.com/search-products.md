# Search Barcodes Inc products

Automatically search Barcodes Inc products on barcodesinc.com. Search barcodesinc.com (barcode scanners, label printers, mobile computers, labels, ID card printers, RFID) by words, model or part number, with the shop's own filters, price range, sort and page size. Returns one page of products: name, part number, link, price, struck price, currency, picture, stock line, badges, attributes, and the filters the list offers. For many brands the shop strikes a minimum advertised price and shows its own price only in the cart: price is then that cart price, list_price the struck one, and price_note gives the words of the shop. A general word (printer) opens a category of the shop and a model name (ds2278) opens the page of that model: page_type says so, and the products are those of that page. A model page has its own number of products per page; with a sort or a filter, the parts of that model on backorder are listed too. A product sold by phone only or discontinued has no price, and price_note says why. No match gives an empty list. The shop shows no rating in its lists, and has no choice of a delivery place: its flag menu only changes the currency, US or Canadian dollars.

- Site: barcodesinc.com
- Address: `reduck/barcodesinc.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barcodesinc.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barcodesinc.com/search-products
```

## Input

- `query` (string, required): Words, a model (DS2278) or a part number (DS2278-SR7U2100PRW).
- `page` (integer, optional): Page of results. has_next_page says when to stop.
- `sort` (string, optional): Order of the products. Default: the order of the shop.
- `limit` (integer, optional): Products per page, from the choices of the shop.
- `currency` (string, optional): Currency of the prices, as the shop's flag menu sets it: USD (United States flag) or CAD (Canadian flag).
- `price_max` (number, optional): Maximum price, in US dollars.
- `price_min` (number, optional): Minimum price, in US dollars.
- `refinements` (array, optional): Filters of the list, each as field:value taken from filters of an earlier call, for example manufacturer:Zebra or ss_availability:In Stock. Values of one field are alternatives; different fields all apply.

## Output

- `url` (string, required): The page the shop answered with.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `page_type` (string, required): search, category or model: the kind of page the shop answered with.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): Null on a model page of several pages, which gives no total.
- `heading` (string | null, optional)
- `promotions` (array, optional): The sales that the shop announces on top of the page.
- `searched_for` (string | null, optional): The words the shop searched instead of the query, when it corrected its spelling.

## FAQ

### What does "Search Barcodes Inc products" do?

Search barcodesinc.com (barcode scanners, label printers, mobile computers, labels, ID card printers, RFID) by words, model or part number, with the shop's own filters, price range, sort and page size. Returns one page of products: name, part number, link, price, struck price, currency, picture, stock line, badges, attributes, and the filters the list offers. For many brands the shop strikes a minimum advertised price and shows its own price only in the cart: price is then that cart price, list_price the struck one, and price_note gives the words of the shop. A general word (printer) opens a category of the shop and a model name (ds2278) opens the page of that model: page_type says so, and the products are those of that page. A model page has its own number of products per page; with a sort or a filter, the parts of that model on backorder are listed too. A product sold by phone only or discontinued has no price, and price_note says why. No match gives an empty list. The shop shows no rating in its lists, and has no choice of a delivery place: its flag menu only changes the currency, US or Canadian dollars.

### How do I automatically search Barcodes Inc products on barcodesinc.com?

Ask an AI agent connected to Reduck to run reduck/barcodesinc.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barcodesinc.com/search-products

### Is there a barcodesinc.com API to search Barcodes Inc products?

You do not need one. "Search Barcodes Inc products" drives the real barcodesinc.com pages in a browser, so it works whether or not barcodesinc.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, currency, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, filters, heading, page_type, promotions, searched_for, has_next_page, total_results.

### Do I need to be logged in to barcodesinc.com?

No. It only uses pages of barcodesinc.com that are reachable without signing in.

### Does it change anything on barcodesinc.com, or only read data?

It only reads. It looks things up on barcodesinc.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barcodesinc.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barcodesinc.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barcodesinc.com/search-products
