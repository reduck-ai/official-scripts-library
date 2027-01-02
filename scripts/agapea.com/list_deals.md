# List Agapea deals

Automatically list Agapea deals on agapea.com. List the products that Agapea (agapea.com), a Spanish bookshop, sells below their regular price, one page of a category at a time. Agapea has no deals page and no filter of reduced products: its discounts (most often the 5% off books) are on the products of its main categories, which tabs lists. Without tab, reads Literatura. Page 1 of a category shows its best sellers, then its latest products; the next pages show the rest, about 45 products each. Each deal gives its ISBN or article number, URL, name, author, publisher, price and the struck-through price before the discount in euros, picture, rating out of 5 when the card shows stars, the presale or sold-out line, and the section of the page it is in. deals is empty when the page shows no reduced product. An unknown tab fails with a not_found error.

- Site: agapea.com
- Address: `reduck/agapea.com/list_deals`
- Updated: 2027-01-02 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/agapea.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/agapea.com/list_deals
```

## Input

- `tab` (string, optional): The category to read, by its id from tabs, e.g. comprar-comic-manga. Default: Literatura.
- `page` (integer, optional): Page of the category. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The main categories of the shop's menu.
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Agapea deals" do?

List the products that Agapea (agapea.com), a Spanish bookshop, sells below their regular price, one page of a category at a time. Agapea has no deals page and no filter of reduced products: its discounts (most often the 5% off books) are on the products of its main categories, which tabs lists. Without tab, reads Literatura. Page 1 of a category shows its best sellers, then its latest products; the next pages show the rest, about 45 products each. Each deal gives its ISBN or article number, URL, name, author, publisher, price and the struck-through price before the discount in euros, picture, rating out of 5 when the card shows stars, the presale or sold-out line, and the section of the page it is in. deals is empty when the page shows no reduced product. An unknown tab fails with a not_found error.

### How do I automatically list Agapea deals on agapea.com?

Ask an AI agent connected to Reduck to run reduck/agapea.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agapea.com/list_deals

### Is there a agapea.com API to list Agapea deals?

You do not need one. "List Agapea deals" drives the real agapea.com pages in a browser, so it works whether or not agapea.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page.

### Do I need to be logged in to agapea.com?

No. It only uses pages of agapea.com that are reachable without signing in.

### Does it change anything on agapea.com, or only read data?

It only reads. It looks things up on agapea.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/agapea.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/agapea.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/agapea.com/list_deals
