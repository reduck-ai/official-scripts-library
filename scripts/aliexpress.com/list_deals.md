# List AliExpress deals

Automatically list AliExpress deals on aliexpress.com. List the deals of AliExpress's SuperDeals page: each product's id, link, title, deal price and price before the discount with the page's text for each, currency, discount in percent, image, rating, review count, sold-count text and, for the flash deals, the units left. Without tab it reads the flash deals at the top of the page; tab takes one id from tabs (the flash deals, or a category tab such as Computer & Office, id 38447093) to read that place only. A category tab gives the first products the page shows for it. Returns every tab the page offers, with its id and label. AliExpress shows the store of the browser's country, with its own deals, prices, currency and language: run it in the buyer's country. It works on a cloud browser with that country (for example country "DE" for a buyer in Germany, "US" for the United States), and on a cloud browser that sends its traffic through the buyer's phone. In the European stores the page shows no price before the discount on the category tabs, and the flash deals show the discount in percent only: list_price and its text are null there. A tab that the page does not offer is refused with the list of tabs.

- Site: aliexpress.com
- Address: `reduck/aliexpress.com/list_deals`
- Updated: 2026-12-10 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aliexpress.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/list_deals
```

## Input

- `tab` (string, optional): A place of the SuperDeals page, by its id from tabs: "flash" for the flash deals, or the id of a category tab (for example 38447093 for Computer & Office). Omit it for the flash deals.

## Output

- `tab` (string, required): The id of the place read.
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string | null, optional): The currency of the store the browser was given, e.g. USD.

## FAQ

### What does "List AliExpress deals" do?

List the deals of AliExpress's SuperDeals page: each product's id, link, title, deal price and price before the discount with the page's text for each, currency, discount in percent, image, rating, review count, sold-count text and, for the flash deals, the units left. Without tab it reads the flash deals at the top of the page; tab takes one id from tabs (the flash deals, or a category tab such as Computer & Office, id 38447093) to read that place only. A category tab gives the first products the page shows for it. Returns every tab the page offers, with its id and label. AliExpress shows the store of the browser's country, with its own deals, prices, currency and language: run it in the buyer's country. It works on a cloud browser with that country (for example country "DE" for a buyer in Germany, "US" for the United States), and on a cloud browser that sends its traffic through the buyer's phone. In the European stores the page shows no price before the discount on the category tabs, and the flash deals show the discount in percent only: list_price and its text are null there. A tab that the page does not offer is refused with the list of tabs.

### How do I automatically list AliExpress deals on aliexpress.com?

Ask an AI agent connected to Reduck to run reduck/aliexpress.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/list_deals

### Is there a aliexpress.com API to list AliExpress deals?

You do not need one. "List AliExpress deals" drives the real aliexpress.com pages in a browser, so it works whether or not aliexpress.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency.

### Do I need to be logged in to aliexpress.com?

No. It only uses pages of aliexpress.com that are reachable without signing in.

### Does it change anything on aliexpress.com, or only read data?

It only reads. It looks things up on aliexpress.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aliexpress.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aliexpress.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aliexpress.com/list_deals
