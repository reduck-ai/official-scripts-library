# Get Samsung deals

Automatically get Samsung deals on samsung.com. Read the current offers of the Samsung store in the US, France or Germany, with deal prices.

- Site: samsung.com
- Address: `reduck/samsung.com/get-deals`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to follow Samsung's promotions. You get every offer card on the page and the deal products of one category, the featured products by default, each with its sale and regular price, saving, stock, badge and rating. The answer lists the other categories you can ask for. Offers change with Samsung's campaigns. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/samsung.com/get-deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/samsung.com/get-deals
```

## Input

- `country` (string, optional): The Samsung store: us (US dollars), fr or de (euros).
- `category` (string, optional): Id of the product category to read, as listed in categories of an earlier run, for example "category2-tab0". Omit for the featured products.

## Output

- `url` (string, required): The offers page read.
- `offers` (array, required): Every offer card of the page, tab by tab, in the page's order.
- `country` (string, required)
- `category` (string, required): Id of the category read.
- `products` (array, required): The deal products of the category read, in the page's order.
- `categories` (array, required): The product categories of the page. Their ids differ from one country to another.

## FAQ

### What does "Get Samsung deals" do?

Read the offers page of the Samsung store of the US, France or Germany. Returns every offer card of the page (its tab, name, description, link and image) and the deal products of one category of its product section, the featured products by default: each with its model code, name, link, image, sale and regular price, saving, currency, stock status, badge (for example Cyber Week Deal), rating and review count. categories lists the categories the page offers, with the id to pass as category to read another one. The offers and categories change with Samsung's campaigns; a category with no product today returns an empty list, and an id the page does not offer fails with an error that lists the ones it does.

### How do I automatically get Samsung deals on samsung.com?

Ask an AI agent connected to Reduck to run reduck/samsung.com/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/samsung.com/get-deals

### Is there a samsung.com API to get Samsung deals?

You do not need one. "Get Samsung deals" drives the real samsung.com pages in a browser, so it works whether or not samsung.com offers an API for this.

### What information do I need to provide?

Optional: country, category.

### What does it return?

It returns url, offers, country, category, products, categories.

### Do I need to be logged in to samsung.com?

No. It only uses pages of samsung.com that are reachable without signing in.

### Does it change anything on samsung.com, or only read data?

It only reads. It looks things up on samsung.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/samsung.com/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/samsung.com/get-deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/samsung.com/get-deals
