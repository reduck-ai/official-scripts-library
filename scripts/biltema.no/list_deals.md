# List Biltema Norway deals

Automatically list Biltema Norway deals on biltema.no. List the products that Biltema's Norwegian shop (biltema.no) sells below their regular price now (Nedsatt pris), 40 at a time: each with its URL, name, article numbers, price and previous price in Norwegian kroner, picture and stock line. tabs lists the shop's offer pages and their product categories: pass the id of one as tab to read it only, such as the multi-buy page (Kjøp flere, spar mer) or the Mix & Match page, whose products have a price for several in multi_buy and usually no previous price. Without tab, the reduced prices of every category are returned. Pass next_cursor back as cursor for the next products; it is null at the end. Give a store by its name to get the stock in that store and its own selection; without one, the stock line counts the stores that have the product.

- Site: biltema.no
- Address: `reduck/biltema.no/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biltema.no/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biltema.no/list_deals
```

## Input

- `tab` (string, optional): An offer page or one of its categories, by its id from tabs. Omit for all reduced prices.
- `store` (string, optional): The store to show stock for, by its name in Biltema's store picker, such as Arendal or Oslo (Alnabru).
- `cursor` (integer, optional): next_cursor of the previous result; 0 for the first products.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required): The offer pages of the shop, and the categories of the page read, with their number of products.
- `deals` (array, required)
- `store` (string | null, required): The store the stock is shown for. Null when none was given.
- `total` (integer, required)
- `next_cursor` (integer | null, required)

## FAQ

### What does "List Biltema Norway deals" do?

List the products that Biltema's Norwegian shop (biltema.no) sells below their regular price now (Nedsatt pris), 40 at a time: each with its URL, name, article numbers, price and previous price in Norwegian kroner, picture and stock line. tabs lists the shop's offer pages and their product categories: pass the id of one as tab to read it only, such as the multi-buy page (Kjøp flere, spar mer) or the Mix & Match page, whose products have a price for several in multi_buy and usually no previous price. Without tab, the reduced prices of every category are returned. Pass next_cursor back as cursor for the next products; it is null at the end. Give a store by its name to get the stock in that store and its own selection; without one, the stock line counts the stores that have the product.

### How do I automatically list Biltema Norway deals on biltema.no?

Ask an AI agent connected to Reduck to run reduck/biltema.no/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.no/list_deals

### Is there a biltema.no API to list Biltema Norway deals?

You do not need one. "List Biltema Norway deals" drives the real biltema.no pages in a browser, so it works whether or not biltema.no offers an API for this.

### What information do I need to provide?

Optional: tab, store, cursor.

### What does it return?

It returns tab, url, tabs, deals, store, total, next_cursor.

### Do I need to be logged in to biltema.no?

No. It only uses pages of biltema.no that are reachable without signing in.

### Does it change anything on biltema.no, or only read data?

It only reads. It looks things up on biltema.no and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biltema.no/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.no/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biltema.no/list_deals
