# List Biltema Denmark deals

Automatically list Biltema Denmark deals on biltema.dk. List the products that Biltema's Danish shop (biltema.dk) sells below their regular price now (Nedsat pris), 40 at a time: each with its URL, name, article numbers, price and previous price in Danish kroner, picture and stock line. tabs lists the shop's offer pages and their product categories: pass the id of one as tab to read it only, such as the multi-buy page (Køb flere spar mere) or the page of offers that mix several products (Mix & Match), whose products have a price for several in multi_buy and no previous price. Without tab, the reduced prices of every category are returned. Pass next_cursor back as cursor for the next products; it is null at the end. Give a store by its name to get the stock in that store and its own selection; without one, the stock line counts the stores that have the product.

- Site: biltema.dk
- Address: `reduck/biltema.dk/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/biltema.dk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/biltema.dk/list_deals
```

## Input

- `tab` (string, optional): An offer page or one of its categories, by its id from tabs. Omit for all reduced prices.
- `store` (string, optional): The store to show stock for, by its name in Biltema's store picker, such as Odense or Aalborg.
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

### What does "List Biltema Denmark deals" do?

List the products that Biltema's Danish shop (biltema.dk) sells below their regular price now (Nedsat pris), 40 at a time: each with its URL, name, article numbers, price and previous price in Danish kroner, picture and stock line. tabs lists the shop's offer pages and their product categories: pass the id of one as tab to read it only, such as the multi-buy page (Køb flere spar mere) or the page of offers that mix several products (Mix & Match), whose products have a price for several in multi_buy and no previous price. Without tab, the reduced prices of every category are returned. Pass next_cursor back as cursor for the next products; it is null at the end. Give a store by its name to get the stock in that store and its own selection; without one, the stock line counts the stores that have the product.

### How do I automatically list Biltema Denmark deals on biltema.dk?

Ask an AI agent connected to Reduck to run reduck/biltema.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.dk/list_deals

### Is there a biltema.dk API to list Biltema Denmark deals?

You do not need one. "List Biltema Denmark deals" drives the real biltema.dk pages in a browser, so it works whether or not biltema.dk offers an API for this.

### What information do I need to provide?

Optional: tab, store, cursor.

### What does it return?

It returns tab, url, tabs, deals, store, total, next_cursor.

### Do I need to be logged in to biltema.dk?

No. It only uses pages of biltema.dk that are reachable without signing in.

### Does it change anything on biltema.dk, or only read data?

It only reads. It looks things up on biltema.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/biltema.dk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/biltema.dk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/biltema.dk/list_deals
