# List Connection.com deals

Automatically list Connection.com deals on connection.com. List the reduced products on a Connection.com deals page: each product's title, URL, SKU, image, current price and struck-through price before the discount. Without tab it reads the Clearance Center, the first place of the shop's Deals menu; tabs lists every place of that menu (Deal of the Week, Open Box, Laptops...) with an id to pass back as tab. A deals page with no reduced product returns an empty deals list. An unknown tab is refused with the list of the places.

- Site: connection.com
- Address: `reduck/connection.com/list_deals`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/connection.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/connection.com/list_deals
```

## Input

- `tab` (string, optional): A deals place by its id from tabs, e.g. clearance-center, deal-of-the-week or clearance-center/open-box. Default: the Clearance Center, the first place of the Deals menu.

## Output

- `tab` (string, required): Id of the deals place read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The places of the shop's Deals menu.
- `deals` (array, required): The products of the page that show a price before a discount, in page order.

## FAQ

### What does "List Connection.com deals" do?

List the reduced products on a Connection.com deals page: each product's title, URL, SKU, image, current price and struck-through price before the discount. Without tab it reads the Clearance Center, the first place of the shop's Deals menu; tabs lists every place of that menu (Deal of the Week, Open Box, Laptops...) with an id to pass back as tab. A deals page with no reduced product returns an empty deals list. An unknown tab is refused with the list of the places.

### How do I automatically list Connection.com deals on connection.com?

Ask an AI agent connected to Reduck to run reduck/connection.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/list_deals

### Is there a connection.com API to list Connection.com deals?

You do not need one. "List Connection.com deals" drives the real connection.com pages in a browser, so it works whether or not connection.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to connection.com?

No. It only uses pages of connection.com that are reachable without signing in.

### Does it change anything on connection.com, or only read data?

It only reads. It looks things up on connection.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/connection.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/connection.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/connection.com/list_deals
