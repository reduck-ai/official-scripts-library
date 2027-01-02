# List Comet deals

Automatically list Comet deals on comet.co.uk. List the reduced products of a deals page of Comet (comet.co.uk, the UK electricals and appliances marketplace): by default the current seasonal sale (for example Seasonal Savings), or another place by its id from tabs (a seasonal event such as Black Friday, or Star Buys). deals holds the products of that page that show a struck-through price, each with id, url (which Get Comet product takes), name, brand, category, price, list_price, rating, review_count, condition, delivery, shipping_price, images and badges. Comet's sale pages also list products with no earlier price: these are left out, and products_on_page counts all the products of the page, so a page can have few deals while has_next_page is true. Returns total (Comet stops counting at 600), the tabs, and the categories that the sale offers, whose ids the category input takes. A sale that is over, or that has nothing for the filters, returns no deals, with the page's words in notice. An unknown tab is refused with the tabs the site has.

- Site: comet.co.uk
- Address: `reduck/comet.co.uk/list_deals`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/comet.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/comet.co.uk/list_deals
```

## Input

- `tab` (string, optional): A deals page by its id from tabs, for example e/seasonal-savings or star-buys. Omit for the current seasonal sale.
- `page` (integer, optional): Page of 60 products. has_next_page says when to stop. Star Buys is one page.
- `sort` (string, optional): Sort order of a seasonal sale: relevance (default), price-lowest, price-highest.
- `category` (string, optional): Keep one category of a seasonal sale, by its id from categories.
- `price_max` (number, optional): Highest price, in pounds, in a seasonal sale.
- `price_min` (number, optional): Lowest price, in pounds, in a seasonal sale.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required): The count the page writes, reduced or not. Comet writes 600 for 600 or more. Null when the page writes none.
- `notice` (string | null, required): The page's words when it lists no product, null otherwise.
- `currency` (string | null, required)
- `categories` (array, required)
- `has_next_page` (boolean, required)
- `products_on_page` (integer, required)

## FAQ

### What does "List Comet deals" do?

List the reduced products of a deals page of Comet (comet.co.uk, the UK electricals and appliances marketplace): by default the current seasonal sale (for example Seasonal Savings), or another place by its id from tabs (a seasonal event such as Black Friday, or Star Buys). deals holds the products of that page that show a struck-through price, each with id, url (which Get Comet product takes), name, brand, category, price, list_price, rating, review_count, condition, delivery, shipping_price, images and badges. Comet's sale pages also list products with no earlier price: these are left out, and products_on_page counts all the products of the page, so a page can have few deals while has_next_page is true. Returns total (Comet stops counting at 600), the tabs, and the categories that the sale offers, whose ids the category input takes. A sale that is over, or that has nothing for the filters, returns no deals, with the page's words in notice. An unknown tab is refused with the tabs the site has.

### How do I automatically list Comet deals on comet.co.uk?

Ask an AI agent connected to Reduck to run reduck/comet.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comet.co.uk/list_deals

### Is there a comet.co.uk API to list Comet deals?

You do not need one. "List Comet deals" drives the real comet.co.uk pages in a browser, so it works whether or not comet.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, category, price_max, price_min.

### What does it return?

It returns tab, url, page, tabs, deals, total, notice, currency, categories, has_next_page, products_on_page.

### Do I need to be logged in to comet.co.uk?

No. It only uses pages of comet.co.uk that are reachable without signing in.

### Does it change anything on comet.co.uk, or only read data?

It only reads. It looks things up on comet.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/comet.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comet.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/comet.co.uk/list_deals
