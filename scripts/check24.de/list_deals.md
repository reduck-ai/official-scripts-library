# List CHECK24 deals

Automatically list CHECK24 deals on check24.de. List the products the CHECK24 price comparison (preisvergleich.check24.de, Germany) marks as deals: their best price among the shops is now below the average best price of the last 90 days. One page of 24 at a time. Without a tab, it reads the deals of the home page tile "Nur echte Deals": deals on products CHECK24 scores 8 or more out of 10. tabs lists the other places: all deals, and the deals of one category; pass the id of one back as tab. Each deal gives the product's id and link (which Get CHECK24 product takes), name, brand, category, price in euros with shipping included, the struck-through average price and the saving, unit price, picture, rating, review count, product score, delivery line and badges. When the saving is smaller once shipping is counted, the card strikes no price: list_price and saving_label are then null, and Get CHECK24 product gives the saving. Pass next_cursor back as cursor for the next page; it is null on the last one. Optional: sort and a price range. A place with no deal gives an empty list. Texts are in German.

- Site: check24.de
- Address: `reduck/check24.de/list_deals`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/check24.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/check24.de/list_deals
```

## Input

- `tab` (string, optional): A place of tabs, by its id: top (the default), all, or category:<name>, e.g. "category:Smartphones".
- `sort` (string, optional): Sort order: relevance (the default), popularity, score_desc (best product score), price_asc (lowest price).
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `price_max` (number, optional): Highest price, in euros, shipping included.
- `price_min` (number, optional): Lowest price, in euros, shipping included.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_results` (integer, optional)

## FAQ

### What does "List CHECK24 deals" do?

List the products the CHECK24 price comparison (preisvergleich.check24.de, Germany) marks as deals: their best price among the shops is now below the average best price of the last 90 days. One page of 24 at a time. Without a tab, it reads the deals of the home page tile "Nur echte Deals": deals on products CHECK24 scores 8 or more out of 10. tabs lists the other places: all deals, and the deals of one category; pass the id of one back as tab. Each deal gives the product's id and link (which Get CHECK24 product takes), name, brand, category, price in euros with shipping included, the struck-through average price and the saving, unit price, picture, rating, review count, product score, delivery line and badges. When the saving is smaller once shipping is counted, the card strikes no price: list_price and saving_label are then null, and Get CHECK24 product gives the saving. Pass next_cursor back as cursor for the next page; it is null on the last one. Optional: sort and a price range. A place with no deal gives an empty list. Texts are in German.

### How do I automatically list CHECK24 deals on check24.de?

Ask an AI agent connected to Reduck to run reduck/check24.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/check24.de/list_deals

### Is there a check24.de API to list CHECK24 deals?

You do not need one. "List CHECK24 deals" drives the real check24.de pages in a browser, so it works whether or not check24.de offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, price_max, price_min.

### What does it return?

It returns tab, url, tabs, deals, next_cursor, total_results.

### Do I need to be logged in to check24.de?

No. It only uses pages of check24.de that are reachable without signing in.

### Does it change anything on check24.de, or only read data?

It only reads. It looks things up on check24.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/check24.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/check24.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/check24.de/list_deals
