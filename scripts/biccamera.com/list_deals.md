# List Bic Camera deals

Automatically list Bic Camera deals on biccamera.com. List the reduced products of biccamera.com (ビックカメラ.com), one page of up to 50 at a time: each with item id, URL, name, brand, price in yen, reduction mark, coupon, other offers, points, picture, rating, review count and delivery line. Without a tab it reads the first category of the site's page of reduced products (値下げ品を探す). tabs lists every place to read: the reduced products of each category, the coupons and the current sale; pass the id of one as tab. The site marks a price as reduced but does not show the earlier price, so list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last one. Tabs change with the site's sales.

- Site: biccamera.com
- Address: `reduck/biccamera.com/list_deals`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biccamera.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biccamera.com/list_deals
```

## Input

- `tab` (string, optional): A place to read, by its id from tabs. Omit for the first category of reduced products.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `zipCode` (string, optional): Japanese postcode the delivery lines are for, e.g. 530-0001. Omit for the site's default place (Toshima, Tokyo).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Bic Camera deals" do?

List the reduced products of biccamera.com (ビックカメラ.com), one page of up to 50 at a time: each with item id, URL, name, brand, price in yen, reduction mark, coupon, other offers, points, picture, rating, review count and delivery line. Without a tab it reads the first category of the site's page of reduced products (値下げ品を探す). tabs lists every place to read: the reduced products of each category, the coupons and the current sale; pass the id of one as tab. The site marks a price as reduced but does not show the earlier price, so list_price is null. Pass next_cursor back as cursor for the next page; it is null on the last one. Tabs change with the site's sales.

### How do I automatically list Bic Camera deals on biccamera.com?

Ask an AI agent connected to Reduck to run reduck/biccamera.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biccamera.com/list_deals

### Is there a biccamera.com API to list Bic Camera deals?

You do not need one. "List Bic Camera deals" drives the real biccamera.com pages in a browser, so it works whether or not biccamera.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor, zipCode.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to biccamera.com?

No. It only uses pages of biccamera.com that are reachable without signing in.

### Does it change anything on biccamera.com, or only read data?

It only reads. It looks things up on biccamera.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biccamera.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biccamera.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biccamera.com/list_deals
