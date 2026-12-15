# List Xiaomi deals

Automatically list Xiaomi deals on mi.com. List the products on the sale and offer pages of the Xiaomi store of the UK, Germany, France, Italy or Spain (mi.com/uk, /de, /fr, /it, /es; the UK by default), the pages its store menu links as its current events. Each product comes with its name, link and slug (for Get Xiaomi product), the price the card shows and whether it is a "from" price, the recommended retail price (UVP, RRP) and the struck-through price when the card shows them, in the store's currency, whether it is sold out, its selling point, rating and review count, pictures and the section of the page it is under. Returns the event pages and their sections in tabs; pass one id back as tab to read only that place. Without tab it reads the first event page of the menu that lists products, which changes with each sale. A product the page shows without a reduction comes with list_price and struck_price null.

- Site: mi.com
- Address: `reduck/mi.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mi.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mi.com/list_deals
```

## Input

- `tab` (string, optional): The id of one place to read, from the tabs of an earlier run: an event page of the store menu (e.g. offer-exclusive-deals) or one section of it (the page id, #, the section id). Leave it out to read the first event page of the store menu that lists products.
- `store` (string, optional): The Xiaomi store: uk (mi.com/uk, pounds), de (Germany), fr (France), it (Italy) or es (Spain), in euros.

## Output

- `tabs` (array, required)
- `deals` (array, required)
- `store` (string, required)
- `tab` (string, optional): The id of the place read.
- `url` (string, optional)
- `page_title` (string | null, optional)

## FAQ

### What does "List Xiaomi deals" do?

List the products on the sale and offer pages of the Xiaomi store of the UK, Germany, France, Italy or Spain (mi.com/uk, /de, /fr, /it, /es; the UK by default), the pages its store menu links as its current events. Each product comes with its name, link and slug (for Get Xiaomi product), the price the card shows and whether it is a "from" price, the recommended retail price (UVP, RRP) and the struck-through price when the card shows them, in the store's currency, whether it is sold out, its selling point, rating and review count, pictures and the section of the page it is under. Returns the event pages and their sections in tabs; pass one id back as tab to read only that place. Without tab it reads the first event page of the menu that lists products, which changes with each sale. A product the page shows without a reduction comes with list_price and struck_price null.

### How do I automatically list Xiaomi deals on mi.com?

Ask an AI agent connected to Reduck to run reduck/mi.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mi.com/list_deals

### Is there a mi.com API to list Xiaomi deals?

You do not need one. "List Xiaomi deals" drives the real mi.com pages in a browser, so it works whether or not mi.com offers an API for this.

### What information do I need to provide?

Optional: tab, store.

### What does it return?

It returns tab, url, tabs, deals, store, page_title.

### Do I need to be logged in to mi.com?

No. It only uses pages of mi.com that are reachable without signing in.

### Does it change anything on mi.com, or only read data?

It only reads. It looks things up on mi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mi.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mi.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mi.com/list_deals
