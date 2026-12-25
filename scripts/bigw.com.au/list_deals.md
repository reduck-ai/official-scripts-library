# List BIG W deals

Automatically list BIG W deals on bigw.com.au. List the reduced products of BIG W Australia (bigw.com.au), one department at a time: article number, link, name, price in Australian dollars, the price before the reduction when BIG W gives it, the saving, the promotion label as BIG W writes it (for example "CLEARANCE", "20% OFF", "BIG DEAL", "1/2 PRICE") and picture. Without tab it reads Womens Clothing; tabs lists the deals pages of the store's menu (toys, home, tech, beauty, books and the others) and its clearance page, whose id goes back as tab. While BIG W's online shop is offline after a cyber attack, each department shows only its first products (up to 48, read_count) out of all it holds (listing_count), with no next page and no filter: the deals are the reduced ones among those. notice is the banner the store shows, which says that prices may differ in-store. A department with nothing reduced returns an empty list. Get BIG W product gives the details of one.

- Site: bigw.com.au
- Address: `reduck/bigw.com.au/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bigw.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bigw.com.au/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Default 69, Womens Clothing, the first of the store's menu.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `notice` (string | null, required): The banner on top of the page, in the store's words. Null when the store shows none.
- `currency` (string, required)
- `read_count` (integer, required): The products the page shows, which the deals come from.
- `listing_count` (integer | null, required): All the products the store counts there, reduced or not.

## FAQ

### What does "List BIG W deals" do?

List the reduced products of BIG W Australia (bigw.com.au), one department at a time: article number, link, name, price in Australian dollars, the price before the reduction when BIG W gives it, the saving, the promotion label as BIG W writes it (for example "CLEARANCE", "20% OFF", "BIG DEAL", "1/2 PRICE") and picture. Without tab it reads Womens Clothing; tabs lists the deals pages of the store's menu (toys, home, tech, beauty, books and the others) and its clearance page, whose id goes back as tab. While BIG W's online shop is offline after a cyber attack, each department shows only its first products (up to 48, read_count) out of all it holds (listing_count), with no next page and no filter: the deals are the reduced ones among those. notice is the banner the store shows, which says that prices may differ in-store. A department with nothing reduced returns an empty list. Get BIG W product gives the details of one.

### How do I automatically list BIG W deals on bigw.com.au?

Ask an AI agent connected to Reduck to run reduck/bigw.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigw.com.au/list_deals

### Is there a bigw.com.au API to list BIG W deals?

You do not need one. "List BIG W deals" drives the real bigw.com.au pages in a browser, so it works whether or not bigw.com.au offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, notice, currency, read_count, listing_count.

### Do I need to be logged in to bigw.com.au?

No. It only uses pages of bigw.com.au that are reachable without signing in.

### Does it change anything on bigw.com.au, or only read data?

It only reads. It looks things up on bigw.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bigw.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigw.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bigw.com.au/list_deals
