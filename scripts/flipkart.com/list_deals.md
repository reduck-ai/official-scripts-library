# List Flipkart deals

Automatically list Flipkart deals on flipkart.com. List the products Flipkart India (flipkart.com) sells below their maximum retail price, from its "Special Price" offer filter, in one of its main categories (Mobiles by default; tabs lists the others with their ids, which tab takes). One page at a time: each deal's product id, name, brand, link, price and struck-through maximum retail price in Indian rupees (INR), the discount in percent as the card shows it, rating with its count, picture, Flipkart Assured and sponsored marks. Also gives the total count, the page and whether a next page exists. A category with no product at a special price returns an empty list.

- Site: flipkart.com
- Address: `reduck/flipkart.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flipkart.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flipkart.com/list_deals
```

## Input

- `tab` (string, optional): A category, by its id from tabs (mobiles, laptops, televisions, headphones, men-tshirts, refrigerators).
- `page` (integer, optional): Result page; has_next_page says whether there is another.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, optional)

## FAQ

### What does "List Flipkart deals" do?

List the products Flipkart India (flipkart.com) sells below their maximum retail price, from its "Special Price" offer filter, in one of its main categories (Mobiles by default; tabs lists the others with their ids, which tab takes). One page at a time: each deal's product id, name, brand, link, price and struck-through maximum retail price in Indian rupees (INR), the discount in percent as the card shows it, rating with its count, picture, Flipkart Assured and sponsored marks. Also gives the total count, the page and whether a next page exists. A category with no product at a special price returns an empty list.

### How do I automatically list Flipkart deals on flipkart.com?

Ask an AI agent connected to Reduck to run reduck/flipkart.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flipkart.com/list_deals

### Is there a flipkart.com API to list Flipkart deals?

You do not need one. "List Flipkart deals" drives the real flipkart.com pages in a browser, so it works whether or not flipkart.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to flipkart.com?

No. It only uses pages of flipkart.com that are reachable without signing in.

### Does it change anything on flipkart.com, or only read data?

It only reads. It looks things up on flipkart.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flipkart.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flipkart.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flipkart.com/list_deals
