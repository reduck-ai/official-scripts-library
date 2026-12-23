# List Gosselin Photo deals

Automatically list Gosselin Photo deals on gosselinphoto.ca. List the reduced products of Gosselin Photo (gosselinphoto.ca, Canada), 24 a page, from one of its sale pages: the current sale event by default, or another tab (all promotions, clearance, exclusive offers, open boxes) by its id from tabs. Each deal has its name, brand, URL, picture, price and price before the discount in CAD, and stock line as the site writes it (in French). Optional: the page and a sort from sorts. A sale page with no product today returns an empty list.

- Site: gosselinphoto.ca
- Address: `reduck/gosselinphoto.ca/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gosselinphoto.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gosselinphoto.ca/list_deals
```

## Input

- `tab` (string, optional): A sale page, by its id from tabs (for example promotions or liquidation). Omit for the current sale event.
- `page` (integer, optional): 0 for the first page of 24 products.
- `sort` (string, optional): A sort from sorts of an earlier call, such as "ec_promo_price asc". Omit for the page's default order.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer, required)
- `page` (integer, optional)
- `sorts` (array, optional)
- `next_page` (integer | null, optional)
- `total_pages` (integer, optional)

## FAQ

### What does "List Gosselin Photo deals" do?

List the reduced products of Gosselin Photo (gosselinphoto.ca, Canada), 24 a page, from one of its sale pages: the current sale event by default, or another tab (all promotions, clearance, exclusive offers, open boxes) by its id from tabs. Each deal has its name, brand, URL, picture, price and price before the discount in CAD, and stock line as the site writes it (in French). Optional: the page and a sort from sorts. A sale page with no product today returns an empty list.

### How do I automatically list Gosselin Photo deals on gosselinphoto.ca?

Ask an AI agent connected to Reduck to run reduck/gosselinphoto.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gosselinphoto.ca/list_deals

### Is there a gosselinphoto.ca API to list Gosselin Photo deals?

You do not need one. "List Gosselin Photo deals" drives the real gosselinphoto.ca pages in a browser, so it works whether or not gosselinphoto.ca offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, sorts, total, next_page, total_pages.

### Do I need to be logged in to gosselinphoto.ca?

No. It only uses pages of gosselinphoto.ca that are reachable without signing in.

### Does it change anything on gosselinphoto.ca, or only read data?

It only reads. It looks things up on gosselinphoto.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gosselinphoto.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gosselinphoto.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gosselinphoto.ca/list_deals
