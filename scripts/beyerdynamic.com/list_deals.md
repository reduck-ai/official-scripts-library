# List beyerdynamic US deals

Automatically list beyerdynamic US deals on beyerdynamic.com. Lists the products of a category page of the beyerdynamic US store (north-america.beyerdynamic.com), such as its sale page, with each product's price, price before discount, discount and deal label.

- Site: beyerdynamic.com
- Address: `reduck/beyerdynamic.com/list_deals`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beyerdynamic.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beyerdynamic.com/list_deals
```

## Input

- `category` (string, required): The category page to read: a path such as "sale" (the deals page of the store) or "headphones", or a full URL of north-america.beyerdynamic.com.

## Output

- `url` (string, optional): URL of the page that was read.
- `count` (number, optional): Number of products returned.
- `items` (array, optional): The products of the page, in the order of the page.
- `category` (string | null, optional): Name of the category, when the page gives it.
- `total_count` (number, optional): Number of products the store gives for the category.

## FAQ

### What does "List beyerdynamic US deals" do?

Lists the products of a category page of the beyerdynamic US store (north-america.beyerdynamic.com), such as its sale page, with each product's price, price before discount, discount and deal label.

### How do I automatically list beyerdynamic US deals on beyerdynamic.com?

Ask an AI agent connected to Reduck to run reduck/beyerdynamic.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beyerdynamic.com/list_deals

### Is there a beyerdynamic.com API to list beyerdynamic US deals?

You do not need one. "List beyerdynamic US deals" drives the real beyerdynamic.com pages in a browser, so it works whether or not beyerdynamic.com offers an API for this.

### What information do I need to provide?

Required: category.

### What does it return?

It returns url, count, items, category, total_count.

### Do I need to be logged in to beyerdynamic.com?

No. It only uses pages of beyerdynamic.com that are reachable without signing in.

### Does it change anything on beyerdynamic.com, or only read data?

It only reads. It looks things up on beyerdynamic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beyerdynamic.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beyerdynamic.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beyerdynamic.com/list_deals
