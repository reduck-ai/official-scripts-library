# List AbeBooks seller sale deals

Automatically list AbeBooks seller sale deals on abebooks.com. List the deals of AbeBooks.com's Seller Sales: the sellers that put their items on sale, each with its discount ("50% off"), in tabs, and the items of one of them, 30 a page, lowest price first. Each deal gives its listing id and URL (for get-product), name, author, ISBN, price and original price in US dollars, the discount and badge as the page writes them, condition, quantity, shipping line and ships-from line (to the U.S.A. by default), and its picture. Without tab, it reads the first seller of the page; pass a seller id from tabs to read another. The page lists its sellers until AbeBooks changes it, also after the sale's end date: then the items can show no discount, and their list_price is null. A seller no longer on the page fails with cause not_found.

- Site: abebooks.com
- Address: `reduck/abebooks.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abebooks.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abebooks.com/list_deals
```

## Input

- `tab` (string, optional): A seller id from tabs. Omit for the first seller of the Seller Sales page.
- `page` (integer, optional): Page of the seller's items, 30 a page.
- `ship_to` (string, optional): Shipping destination of the site's preferences, as a three-letter country code (USA, CAN, GBR).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The sellers on sale, in the page's order.
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `seller` (object, optional)
- `currency` (string, optional)
- `total_results` (string | null, optional)

## FAQ

### What does "List AbeBooks seller sale deals" do?

List the deals of AbeBooks.com's Seller Sales: the sellers that put their items on sale, each with its discount ("50% off"), in tabs, and the items of one of them, 30 a page, lowest price first. Each deal gives its listing id and URL (for get-product), name, author, ISBN, price and original price in US dollars, the discount and badge as the page writes them, condition, quantity, shipping line and ships-from line (to the U.S.A. by default), and its picture. Without tab, it reads the first seller of the page; pass a seller id from tabs to read another. The page lists its sellers until AbeBooks changes it, also after the sale's end date: then the items can show no discount, and their list_price is null. A seller no longer on the page fails with cause not_found.

### How do I automatically list AbeBooks seller sale deals on abebooks.com?

Ask an AI agent connected to Reduck to run reduck/abebooks.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.com/list_deals

### Is there a abebooks.com API to list AbeBooks seller sale deals?

You do not need one. "List AbeBooks seller sale deals" drives the real abebooks.com pages in a browser, so it works whether or not abebooks.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, ship_to.

### What does it return?

It returns tab, url, page, tabs, deals, seller, currency, has_next_page, total_results.

### Do I need to be logged in to abebooks.com?

No. It only uses pages of abebooks.com that are reachable without signing in.

### Does it change anything on abebooks.com, or only read data?

It only reads. It looks things up on abebooks.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abebooks.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abebooks.com/list_deals
