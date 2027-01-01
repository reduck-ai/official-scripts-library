# List Better World Books deals

Automatically list Better World Books deals on betterworldbooks.com. The books of a deals page of Better World Books (US store), from its "Deals & Offers" page: by default Shelf Steals®, used books whose extra discount (15% off 4+, 20% off 6+ on that page's banner) the cart applies. Returns the deals pages in tabs (pass an id back as tab) and the books of the page in deals, in page order (a book can appear in more than one row), each with its url, name, author, format, price, condition and badges. Cards show no struck price: list_price is null.

- Site: betterworldbooks.com
- Address: `reduck/betterworldbooks.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/betterworldbooks.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/betterworldbooks.com/list_deals
```

## Input

- `tab` (string, optional): The deals page to read, by its id in tabs: shelf_steals (Shelf Steals®) or textbooks (Textbooks).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The deals pages that the Deals & Offers page links to.
- `deals` (array, required)
- `currency` (string, required): USD.

## FAQ

### What does "List Better World Books deals" do?

The books of a deals page of Better World Books (US store), from its "Deals & Offers" page: by default Shelf Steals®, used books whose extra discount (15% off 4+, 20% off 6+ on that page's banner) the cart applies. Returns the deals pages in tabs (pass an id back as tab) and the books of the page in deals, in page order (a book can appear in more than one row), each with its url, name, author, format, price, condition and badges. Cards show no struck price: list_price is null.

### How do I automatically list Better World Books deals on betterworldbooks.com?

Ask an AI agent connected to Reduck to run reduck/betterworldbooks.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/betterworldbooks.com/list_deals

### Is there a betterworldbooks.com API to list Better World Books deals?

You do not need one. "List Better World Books deals" drives the real betterworldbooks.com pages in a browser, so it works whether or not betterworldbooks.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency.

### Do I need to be logged in to betterworldbooks.com?

No. It only uses pages of betterworldbooks.com that are reachable without signing in.

### Does it change anything on betterworldbooks.com, or only read data?

It only reads. It looks things up on betterworldbooks.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/betterworldbooks.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/betterworldbooks.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/betterworldbooks.com/list_deals
