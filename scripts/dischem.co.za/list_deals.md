# List Dis-Chem deals

Automatically list Dis-Chem deals on dischem.co.za. List the products on promotion at Dis-Chem (dischem.co.za), the South African pharmacy, health and beauty retailer, one page of up to 40 at a time. Without tab, the script reads On Promotion, the site's list of all its promotions. tabs lists the promotion pages the site offers now, each with the id to pass as tab. Each product has its price in rand and its list_price (the struck-through price). price is often the price for members of the site's Better Rewards programme, and a visitor who is not a member then pays list_price in the cart: price_note gives the words the site shows about it. filters gives the site's own filters, such as the discount type (20% off, 50% off, 2 + 1 cheapest free), price range and brand. An offer on several items, or one that has not started yet, leaves the price as it is: its products have a null list_price. Pass next_cursor back as cursor, with the same tab, sort and filters, for the next page; it is null on the last one. A promotion with no product returns an empty list.

- Site: dischem.co.za
- Address: `reduck/dischem.co.za/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dischem.co.za/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dischem.co.za/list_deals
```

## Input

- `tab` (string, optional): A promotion page, by its id from tabs. Omit for On Promotion, all the promotions.
- `sort` (string, optional): Sort order of the site. It sorts a reduced product by its list_price.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `filters` (array, optional): Filters as name:value, from filters of an earlier call, for example always_on_discount_type:POF_50. price takes any range in rand, for example price:50-200, and the site compares it with the list_price of a reduced product. Two values of one name widen the list, two names narrow it.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array | null, required): Null when the site's list of promotions could not be read, and on the pages after the first.
- `deals` (array, required)
- `filters` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, required)
- `title` (string | null, optional)

## FAQ

### What does "List Dis-Chem deals" do?

List the products on promotion at Dis-Chem (dischem.co.za), the South African pharmacy, health and beauty retailer, one page of up to 40 at a time. Without tab, the script reads On Promotion, the site's list of all its promotions. tabs lists the promotion pages the site offers now, each with the id to pass as tab. Each product has its price in rand and its list_price (the struck-through price). price is often the price for members of the site's Better Rewards programme, and a visitor who is not a member then pays list_price in the cart: price_note gives the words the site shows about it. filters gives the site's own filters, such as the discount type (20% off, 50% off, 2 + 1 cheapest free), price range and brand. An offer on several items, or one that has not started yet, leaves the price as it is: its products have a null list_price. Pass next_cursor back as cursor, with the same tab, sort and filters, for the next page; it is null on the last one. A promotion with no product returns an empty list.

### How do I automatically list Dis-Chem deals on dischem.co.za?

Ask an AI agent connected to Reduck to run reduck/dischem.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dischem.co.za/list_deals

### Is there a dischem.co.za API to list Dis-Chem deals?

You do not need one. "List Dis-Chem deals" drives the real dischem.co.za pages in a browser, so it works whether or not dischem.co.za offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, filters.

### What does it return?

It returns tab, url, tabs, deals, title, filters, next_cursor, total_results.

### Do I need to be logged in to dischem.co.za?

No. It only uses pages of dischem.co.za that are reachable without signing in.

### Does it change anything on dischem.co.za, or only read data?

It only reads. It looks things up on dischem.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dischem.co.za/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dischem.co.za/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dischem.co.za/list_deals
