# List Columbia Canada deals

Automatically list Columbia Canada deals on columbiasportswear.ca. List the reduced products of Columbia Sportswear's Canadian store (columbiasportswear.ca, in English), from its Sale section: for each, its id, name, link, price, highest price when colours differ in price (price_max), price before the discount (list_price), rating, badges, picture and colours. tabs gives the sections of the sale and their parts, each with the id to pass as tab. refinements gives the filters of the section read. Pass next_cursor back as cursor for the next products; it is null at the end. A product of the section that shows no price before a discount is left out, so a page can hold fewer than 48 deals. The listing can leave out a colour that is nearly sold out, so price_max can be under the dearest colour. Prices are in Canadian dollars.

- Site: columbiasportswear.ca
- Address: `reduck/columbiasportswear.ca/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/columbiasportswear.ca/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/columbiasportswear.ca/list_deals
```

## Input

- `tab` (string, optional): A section of the sale, by its id from tabs. Omit for the whole sale.
- `sort` (string, optional): The store's sort orders: featured-new (Featured, the default), newest, price-high-to-low, price-low-to-high, top-rated.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.
- `refinements` (array, optional): Filters, each as group:value, taken from the value of an option in refinements of an earlier call. Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `refinements` (array, required)
- `tab` (string, optional)
- `total_results` (integer, optional)

## FAQ

### What does "List Columbia Canada deals" do?

List the reduced products of Columbia Sportswear's Canadian store (columbiasportswear.ca, in English), from its Sale section: for each, its id, name, link, price, highest price when colours differ in price (price_max), price before the discount (list_price), rating, badges, picture and colours. tabs gives the sections of the sale and their parts, each with the id to pass as tab. refinements gives the filters of the section read. Pass next_cursor back as cursor for the next products; it is null at the end. A product of the section that shows no price before a discount is left out, so a page can hold fewer than 48 deals. The listing can leave out a colour that is nearly sold out, so price_max can be under the dearest colour. Prices are in Canadian dollars.

### How do I automatically list Columbia Canada deals on columbiasportswear.ca?

Ask an AI agent connected to Reduck to run reduck/columbiasportswear.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/columbiasportswear.ca/list_deals

### Is there a columbiasportswear.ca API to list Columbia Canada deals?

You do not need one. "List Columbia Canada deals" drives the real columbiasportswear.ca pages in a browser, so it works whether or not columbiasportswear.ca offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, refinements.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, refinements, total_results.

### Do I need to be logged in to columbiasportswear.ca?

No. It only uses pages of columbiasportswear.ca that are reachable without signing in.

### Does it change anything on columbiasportswear.ca, or only read data?

It only reads. It looks things up on columbiasportswear.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/columbiasportswear.ca/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/columbiasportswear.ca/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/columbiasportswear.ca/list_deals
