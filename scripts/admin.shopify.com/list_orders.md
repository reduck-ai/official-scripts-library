# List Shopify store orders

Automatically list Shopify store orders on admin.shopify.com. List the orders of your Shopify store with customer, total, payment status, fulfilment status and date.

- Site: admin.shopify.com
- Address: `reduck/admin.shopify.com/list_orders`
- Updated: 2026-12-01 (v8)
- Author: Reduck AI (reduck)

## About

Use it to follow new orders or find the orders to ship. It reads the orders from the Shopify admin. It needs a browser signed in to the Shopify admin.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/admin.shopify.com/list_orders`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/admin.shopify.com/list_orders
```

## Input

- `limit` (integer, optional): Maximum number of orders to return in this page.
- `query` (string, optional): Free-text search as typed in the admin's order search box (order number, customer name or email, and more). Shopify search syntax such as tag:wholesale is also accepted.
- `store` (string, optional): The store handle as it appears in the admin URL. Omit it to use the store the signed-in admin opens by default.
- `cursor` (string, optional): The nextCursor from a previous call, to get the next page. Omit for the first page.
- `status` (string, optional): Only return orders with this order status.
- `financialStatus` (string, optional): Only return orders with this payment status.
- `fulfillmentStatus` (string, optional): Only return orders with this fulfilment status.

## Output

- `count` (integer, required)
- `store` (string, required)
- `orders` (array, required)
- `search` (string | null, required): The search string sent to Shopify, or null when unfiltered.
- `hasMore` (boolean, required)
- `shopName` (string | null, optional)
- `nextCursor` (string | null, optional): Pass as cursor to get the next page; null on the last page.

## FAQ

### What does "List Shopify store orders" do?

Lists orders from the signed-in Shopify admin, with the order number, customer, total, payment and fulfilment status and date.

### How do I automatically list Shopify store orders on admin.shopify.com?

Ask an AI agent connected to Reduck to run reduck/admin.shopify.com/list_orders, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/admin.shopify.com/list_orders

### Is there a admin.shopify.com API to list Shopify store orders?

You do not need one. "List Shopify store orders" drives the real admin.shopify.com pages in a browser, so it works whether or not admin.shopify.com offers an API for this.

### What information do I need to provide?

Optional: limit, query, store, cursor, status, financialStatus, fulfillmentStatus.

### What does it return?

It returns count, store, orders, search, hasMore, shopName, nextCursor.

### Do I need to be logged in to admin.shopify.com?

Yes. It acts as you on admin.shopify.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for admin.shopify.com.

### Does it change anything on admin.shopify.com, or only read data?

It only reads. It looks things up on admin.shopify.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/admin.shopify.com/list_orders, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/admin.shopify.com/list_orders

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/admin.shopify.com/list_orders
