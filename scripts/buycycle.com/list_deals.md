# List buycycle deals

Automatically list buycycle deals on buycycle.com. List the products that buycycle.com, the marketplace of used and new bikes, cycling parts, running and winter sports gear, sells below their recommended retail price (PCP, UVP, RRP), which the site strikes through beside the price. The site has no deals page, so this reads one page of its catalogue, or of one category of its menu (tab), and returns the reduced products of that page in deals: a page holds 52 products, and many of them are reduced. Each deal has its name, URL, slug, price, list_price, pictures, condition, attributes and badges. price includes the buyer protection that comes with every purchase, and not the delivery; minPrice and maxPrice apply to item_price, the seller's price without it. tabs gives the categories of the menu of the page that was read: without tab, those of the whole shop. Pass next_cursor back as cursor for the next page; it is null on the last one. country sets the country to deliver to (Italy by default). A tab that the site does not have is refused with an error.

- Site: buycycle.com
- Address: `reduck/buycycle.com/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buycycle.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buycycle.com/list_deals
```

## Input

- `tab` (string, optional): A category of the site's menu, by its id from tabs, for example main-types/bikes. Omit for the whole shop.
- `sort` (string, optional): Sort order: relevance (the site's default), new (most recent), highest-price, lowest-price.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `country` (string, optional): Code of the country to deliver to (IT, DE, FR, NL, US), from the countries of the site's settings.
- `language` (string, optional): Language of the store, among those the site offers for the country (it, de, fr, es, en). Default: Italian for Italy, English for another country.
- `maxPrice` (integer, optional): Maximum price, in the currency of the store.
- `minPrice` (integer, optional): Minimum price, in the currency of the store.
- `refinements` (array, optional): The site's filters, each as group:value from refinements of an earlier call, for example "brands:canyon" or "conditions:4". Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `tab` (string | null, optional)
- `total` (integer, optional): The number of products the site counts here, reduced or not.
- `category` (array, optional): The category the page shows, from the widest to the narrowest.
- `refinements` (array, optional)
- `products_on_page` (integer, optional): The number of products the page lists, reduced or not.

## FAQ

### What does "List buycycle deals" do?

List the products that buycycle.com, the marketplace of used and new bikes, cycling parts, running and winter sports gear, sells below their recommended retail price (PCP, UVP, RRP), which the site strikes through beside the price. The site has no deals page, so this reads one page of its catalogue, or of one category of its menu (tab), and returns the reduced products of that page in deals: a page holds 52 products, and many of them are reduced. Each deal has its name, URL, slug, price, list_price, pictures, condition, attributes and badges. price includes the buyer protection that comes with every purchase, and not the delivery; minPrice and maxPrice apply to item_price, the seller's price without it. tabs gives the categories of the menu of the page that was read: without tab, those of the whole shop. Pass next_cursor back as cursor for the next page; it is null on the last one. country sets the country to deliver to (Italy by default). A tab that the site does not have is refused with an error.

### How do I automatically list buycycle deals on buycycle.com?

Ask an AI agent connected to Reduck to run reduck/buycycle.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buycycle.com/list_deals

### Is there a buycycle.com API to list buycycle deals?

You do not need one. "List buycycle deals" drives the real buycycle.com pages in a browser, so it works whether or not buycycle.com offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, country, language, maxPrice, minPrice, refinements.

### What does it return?

It returns tab, url, tabs, deals, total, category, next_cursor, refinements, products_on_page.

### Do I need to be logged in to buycycle.com?

No. It only uses pages of buycycle.com that are reachable without signing in.

### Does it change anything on buycycle.com, or only read data?

It only reads. It looks things up on buycycle.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buycycle.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buycycle.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buycycle.com/list_deals
