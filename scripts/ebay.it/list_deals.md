# List eBay.it deals

Automatically list eBay.it deals on ebay.it. List the deals of ebay.it (eBay Imperdibili), 24 at a time: the trending deals (the default), the deals of one category (for example elettronica/smartphone), a top category such as elettronica (its deals as drawn, with no next page), or a featured collection (featured/<name>). The ids of these places are in tabs, read from the deals menu of the site. Each deal gives its item id (the input of get-product), link, title, price in euros and the price text as shown (a range when the listing has variants), the struck-through previous price and the discount label as eBay writes them, the delivery line, the stock note, the badge (for example Ricondizionato) and picture, plus how many deals the list holds. Pass next_cursor back as cursor for the next 24; it is null after the last page. A tab that eBay does not know fails with an error that lists the tabs online. Texts are in Italian. Run it on a cloud browser with country IT, or on a paired device.

- Site: ebay.it
- Address: `reduck/ebay.it/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ebay.it/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ebay.it/list_deals
```

## Input

- `tab` (string, optional): The deals place, by its id from tabs: trending/all (trending deals, the default), a category such as elettronica/smartphone, a top category such as elettronica, or a featured collection such as featured/<name>.
- `cursor` (integer, optional): next_cursor of the previous call; 0 for the first 24 deals.

## Output

- `tab` (string, required): The id of the place read.
- `url` (string, required): The deals page of this tab.
- `tabs` (array, required): The deals places of the site's deals menu: categories, trending and featured collections.
- `deals` (array, required): The deals, in eBay's order.
- `cursor` (integer, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next 24. Null after the last page.
- `total` (integer | null, optional): How many deals the list holds, as eBay counts them (mostra 48 di 100). Null on a top category page.
- `empty_reason` (string | null, optional): Why deals is empty, when it is.

## FAQ

### What does "List eBay.it deals" do?

List the deals of ebay.it (eBay Imperdibili), 24 at a time: the trending deals (the default), the deals of one category (for example elettronica/smartphone), a top category such as elettronica (its deals as drawn, with no next page), or a featured collection (featured/<name>). The ids of these places are in tabs, read from the deals menu of the site. Each deal gives its item id (the input of get-product), link, title, price in euros and the price text as shown (a range when the listing has variants), the struck-through previous price and the discount label as eBay writes them, the delivery line, the stock note, the badge (for example Ricondizionato) and picture, plus how many deals the list holds. Pass next_cursor back as cursor for the next 24; it is null after the last page. A tab that eBay does not know fails with an error that lists the tabs online. Texts are in Italian. Run it on a cloud browser with country IT, or on a paired device.

### How do I automatically list eBay.it deals on ebay.it?

Ask an AI agent connected to Reduck to run reduck/ebay.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.it/list_deals

### Is there a ebay.it API to list eBay.it deals?

You do not need one. "List eBay.it deals" drives the real ebay.it pages in a browser, so it works whether or not ebay.it offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, total, cursor, next_cursor, empty_reason.

### Do I need to be logged in to ebay.it?

No. It only uses pages of ebay.it that are reachable without signing in.

### Does it change anything on ebay.it, or only read data?

It only reads. It looks things up on ebay.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ebay.it/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ebay.it/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ebay.it/list_deals
