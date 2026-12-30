# Search TechBBS marketplace ads

Automatically search TechBBS marketplace ads on bbs.io-tech.fi. Search the classified ads of TechBBS (bbs.io-tech.fi), the marketplace of the Finnish tech forum io-tech, by keyword. A visitor searches by one keyword (avainsana), which sellers put on their ads: a model ("rtx 3080", "3080"), a brand ("asus"), a kind of item ("näytönohjain") or a town ("tampere"). Case does not matter, but the keyword must match in full: a longer phrase such as "asus rtx 3080 10gb" usually matches nothing, so search the model alone. Returns one page of up to 20 results, newest first: each ad's id, link, title, type as the forum writes it (Myydään for sale, Ostetaan wanted, Myyty sold, Vaihdetaan swap), the price in euros and as the seller wrote it, the start of the ad's text, how it is handed over when that text says it, category, keywords, seller, date and number of replies. Sold ads stay listed: read ad_type. A wanted ad has a null price, and so has an ad with a price range or several prices: price_text gives the words. An ad whose price was lowered can show both prices there ("30€ 20€"), without saying which one is struck through: Get a TechBBS marketplace ad tells them apart. Results carry no picture: the ad has them. Threads with the keyword that are not ads come apart in other_threads. A keyword the forum does not know returns an empty list, with the forum's message. Texts are in Finnish.

- Site: bbs.io-tech.fi
- Address: `reduck/bbs.io-tech.fi/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bbs.io-tech.fi/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bbs.io-tech.fi/search-products
```

## Input

- `query` (string, required): One keyword, as sellers write it on their ads: "rtx 3080", "iphone", "tampere". It must match in full. No comma: visitors can search one keyword at a time.
- `page` (integer, optional): Result page, 20 threads each. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `other_threads` (array, required): Discussions of the forum that carry the keyword, on the same page of results.
- `message` (string | null, optional): What the forum says when it does not know the keyword. Null when it does.
- `total_pages` (integer, optional)

## FAQ

### What does "Search TechBBS marketplace ads" do?

Search the classified ads of TechBBS (bbs.io-tech.fi), the marketplace of the Finnish tech forum io-tech, by keyword. A visitor searches by one keyword (avainsana), which sellers put on their ads: a model ("rtx 3080", "3080"), a brand ("asus"), a kind of item ("näytönohjain") or a town ("tampere"). Case does not matter, but the keyword must match in full: a longer phrase such as "asus rtx 3080 10gb" usually matches nothing, so search the model alone. Returns one page of up to 20 results, newest first: each ad's id, link, title, type as the forum writes it (Myydään for sale, Ostetaan wanted, Myyty sold, Vaihdetaan swap), the price in euros and as the seller wrote it, the start of the ad's text, how it is handed over when that text says it, category, keywords, seller, date and number of replies. Sold ads stay listed: read ad_type. A wanted ad has a null price, and so has an ad with a price range or several prices: price_text gives the words. An ad whose price was lowered can show both prices there ("30€ 20€"), without saying which one is struck through: Get a TechBBS marketplace ad tells them apart. Results carry no picture: the ad has them. Threads with the keyword that are not ads come apart in other_threads. A keyword the forum does not know returns an empty list, with the forum's message. Texts are in Finnish.

### How do I automatically search TechBBS marketplace ads on bbs.io-tech.fi?

Ask an AI agent connected to Reduck to run reduck/bbs.io-tech.fi/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bbs.io-tech.fi/search-products

### Is there a bbs.io-tech.fi API to search TechBBS marketplace ads?

You do not need one. "Search TechBBS marketplace ads" drives the real bbs.io-tech.fi pages in a browser, so it works whether or not bbs.io-tech.fi offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, message, total_pages, has_next_page, other_threads.

### Do I need to be logged in to bbs.io-tech.fi?

No. It only uses pages of bbs.io-tech.fi that are reachable without signing in.

### Does it change anything on bbs.io-tech.fi, or only read data?

It only reads. It looks things up on bbs.io-tech.fi and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bbs.io-tech.fi/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bbs.io-tech.fi/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bbs.io-tech.fi/search-products
