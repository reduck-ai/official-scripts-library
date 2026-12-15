# Get Amazon.es bestsellers by category

Automatically get Amazon.es bestsellers by category on amazon.es. Get the Amazon.es Best Sellers list of a category, with rank, title, price, rating and review count.

- Site: amazon.es
- Address: `reduck/amazon.es/get_bestsellers_category`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## About

Use it to see what sells best in one category on Amazon Spain. Give the category's name as it shows in the Best Sellers link. Prices are in euros unless the browser prefers another currency. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.es/get_bestsellers_category`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.es/get_bestsellers_category
```

## Input

- `category` (string, required): The category's URL slug, for example electronics or books, as shown in the Best Sellers URL.
- `limit` (integer, optional): Max products to return, in Amazon's rank order. The page renders 30 without scrolling.

## Output

- `category` (string, required)
- `currency` (string, required): ISO 4217 code of the currency of every price in this result, as the store displays it: the store's own (euros (EUR)) unless the browser prefers another, which Amazon then shows instead.
- `products` (array, required)

## FAQ

### What does "Get Amazon.es bestsellers by category" do?

Read Amazon.es's Best Sellers list for a top-level category: rank, ASIN, title, price, rating and review count. Prices are in the currency the store displays, returned as currency: euros unless the browser prefers another. Pass the category's URL slug, as it appears on amazon.es/gp/bestsellers. When Amazon refuses this browser, the run fails with cause "blocked": run it again from another browser.

### How do I automatically get Amazon.es bestsellers by category on amazon.es?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get_bestsellers_category, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get_bestsellers_category

### Is there a amazon.es API to get Amazon.es bestsellers by category?

You do not need one. "Get Amazon.es bestsellers by category" drives the real amazon.es pages in a browser, so it works whether or not amazon.es offers an API for this.

### What information do I need to provide?

Required: category. Optional: limit.

### What does it return?

It returns category, currency, products.

### Do I need to be logged in to amazon.es?

No. It only uses pages of amazon.es that are reachable without signing in.

### Does it change anything on amazon.es, or only read data?

It only reads. It looks things up on amazon.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get_bestsellers_category, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get_bestsellers_category

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.es/get_bestsellers_category
