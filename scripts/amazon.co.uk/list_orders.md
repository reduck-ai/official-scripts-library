# List Amazon.co.uk orders

Automatically list Amazon.co.uk orders on amazon.co.uk. List your Amazon.co.uk orders for a period, with items, totals and status.

- Site: amazon.co.uk
- Address: `reduck/amazon.co.uk/list_orders`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

You get 10 orders a page, each with its number, date, total, items and the status Your Orders shows, such as Cancelled or Arriving Friday. Use an order number with the cancel script. A period with no orders gives an empty list. It needs a browser signed in to Amazon.co.uk.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.co.uk/list_orders`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/list_orders
```

## Input

- `page` (integer, optional): Page of 10 orders, from 1.
- `time_filter` (string, optional): The period of Your Orders: last30, months-3, or year-YYYY (for example year-2026).

## Output

- `orders` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `time_filter` (string, optional)

## FAQ

### What does "List Amazon.co.uk orders" do?

List the orders of your Amazon.co.uk account for a period, 10 per page: each order's number, date, total, its items (ASIN and title) and its status as Your Orders shows it, for example "Cancelled" or "Arriving Friday", with the line under it. Pass an order number to Cancel Amazon.co.uk order. A period with no orders returns an empty list.

### How do I automatically list Amazon.co.uk orders on amazon.co.uk?

Ask an AI agent connected to Reduck to run reduck/amazon.co.uk/list_orders, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/list_orders

### Is there a amazon.co.uk API to list Amazon.co.uk orders?

You do not need one. "List Amazon.co.uk orders" drives the real amazon.co.uk pages in a browser, so it works whether or not amazon.co.uk offers an API for this.

### What information do I need to provide?

Optional: page, time_filter.

### What does it return?

It returns page, orders, time_filter, has_next_page.

### Do I need to be logged in to amazon.co.uk?

Yes. It acts as you on amazon.co.uk: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for amazon.co.uk.

### Does it change anything on amazon.co.uk, or only read data?

It only reads. It looks things up on amazon.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.co.uk/list_orders, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/list_orders

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.co.uk/list_orders
