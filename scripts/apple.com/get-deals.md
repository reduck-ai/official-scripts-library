# Get Apple Store deals

Automatically get Apple Store deals on apple.com. Get the Apple Certified Refurbished deals of the Apple Store in the US, France or Germany, for one product category.

- Site: apple.com
- Address: `reduck/apple.com/get-deals`
- Updated: 2026-12-12 (v1)
- Author: Reduck AI (reduck)

## About

Use it to find a cheaper Mac, iPad, iPhone, Watch, Apple TV, HomePod or accessory. You get every product of the category, lowest price first, with its price, link, delivery estimate and attributes like model, color and storage. The store shows no original price or saving for these products. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/apple.com/get-deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/apple.com/get-deals
```

## Input

- `category` (string, required): The category of deals to list.
- `country` (string, optional): The Apple Store: us (English, US dollars), fr (French, euros) or de (German, euros).

## Output

- `url` (string, required): The deals page read.
- `items` (array, required): Every product of the category, in the store's order. Empty when the category has none today.
- `country` (string, required)
- `category` (string, required)
- `total_results` (integer, optional): Number of products listed.

## FAQ

### What does "Get Apple Store deals" do?

List the deals of the Apple Store of the US, France or Germany for one category (Mac, iPad, iPhone, Watch, Apple TV, HomePod or accessories). The Apple Store's deals are its Apple Certified Refurbished products: its own special deals link opens them. Returns every product of the category at once, in the store's order (lowest price first), each with its part number, name, link, price and currency, image, delivery estimate and attributes (model, color, size, storage, chip, year…) as the store names them. Some products show a struck-through original price, which this script does not return: List Apple Store deals gives it. A category with no product today returns an empty list; a category the store of that country does not have fails with an error that says so.

### How do I automatically get Apple Store deals on apple.com?

Ask an AI agent connected to Reduck to run reduck/apple.com/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/apple.com/get-deals

### Is there a apple.com API to get Apple Store deals?

You do not need one. "Get Apple Store deals" drives the real apple.com pages in a browser, so it works whether or not apple.com offers an API for this.

### What information do I need to provide?

Required: category. Optional: country.

### What does it return?

It returns url, items, country, category, total_results.

### Do I need to be logged in to apple.com?

No. It only uses pages of apple.com that are reachable without signing in.

### Does it change anything on apple.com, or only read data?

It only reads. It looks things up on apple.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/apple.com/get-deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/apple.com/get-deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/apple.com/get-deals
