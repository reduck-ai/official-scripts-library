# List AbeBooks UK seller sale deals

Automatically list AbeBooks UK seller sale deals on abebooks.co.uk. List the deals of AbeBooks.co.uk's Seller Sales: the sellers that put their items on sale, each with its discount ("50% off"), in tabs, and the items of one of them, 30 a page, lowest price first. Each deal gives its listing id and URL (for get-product), name, author, ISBN, price and original price in pounds sterling, the discount and badge as the page writes them, condition, quantity, shipping line and ships-from line (to the United Kingdom by default), and its picture. Without tab, it reads the first seller of the page; pass a seller id from tabs to read another. Between two monthly sales the page lists no seller: deals and tabs are then empty, and notice gives the page's own words (for example "December sales now closed. Come January 4th to find more great deals on books."). A seller no longer on the page fails with cause not_found.

- Site: abebooks.co.uk
- Address: `reduck/abebooks.co.uk/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abebooks.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abebooks.co.uk/list_deals
```

## Input

- `tab` (string, optional): A seller id from tabs. Omit for the first seller of the Seller Sales page.
- `page` (integer, optional): Page of the seller's items, 30 a page.
- `ship_to` (string, optional): Shipping destination of the site's preferences, as a three-letter country code (GBR, IRL, USA).

## Output

- `tab` (string | null, required): The seller read. Null when the page lists no seller.
- `url` (string, required)
- `tabs` (array, required): The sellers on sale, in the page's order.
- `deals` (array, required)
- `notice` (string | null, required): The first paragraph of the Seller Sales page when it lists no seller, in its words. Null when it lists sellers.
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `seller` (object | null, optional)
- `currency` (string, optional)
- `total_results` (string | null, optional)

## FAQ

### What does "List AbeBooks UK seller sale deals" do?

List the deals of AbeBooks.co.uk's Seller Sales: the sellers that put their items on sale, each with its discount ("50% off"), in tabs, and the items of one of them, 30 a page, lowest price first. Each deal gives its listing id and URL (for get-product), name, author, ISBN, price and original price in pounds sterling, the discount and badge as the page writes them, condition, quantity, shipping line and ships-from line (to the United Kingdom by default), and its picture. Without tab, it reads the first seller of the page; pass a seller id from tabs to read another. Between two monthly sales the page lists no seller: deals and tabs are then empty, and notice gives the page's own words (for example "December sales now closed. Come January 4th to find more great deals on books."). A seller no longer on the page fails with cause not_found.

### How do I automatically list AbeBooks UK seller sale deals on abebooks.co.uk?

Ask an AI agent connected to Reduck to run reduck/abebooks.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.co.uk/list_deals

### Is there a abebooks.co.uk API to list AbeBooks UK seller sale deals?

You do not need one. "List AbeBooks UK seller sale deals" drives the real abebooks.co.uk pages in a browser, so it works whether or not abebooks.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page, ship_to.

### What does it return?

It returns tab, url, page, tabs, deals, notice, seller, currency, has_next_page, total_results.

### Do I need to be logged in to abebooks.co.uk?

No. It only uses pages of abebooks.co.uk that are reachable without signing in.

### Does it change anything on abebooks.co.uk, or only read data?

It only reads. It looks things up on abebooks.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abebooks.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abebooks.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abebooks.co.uk/list_deals
