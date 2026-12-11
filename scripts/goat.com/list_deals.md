# List GOAT deals

Automatically list GOAT deals on goat.com. Lists the products GOAT (goat.com, US store) sells on sale, 36 at a time in the site's order. The tab sale reads the site's Sale filter over the whole shop; tabs gives the other places: each collection of the site's menu, read with the Sale filter. A seasonal sale collection can be read by its slug too, for example collection:winter-sale. Each deal has its name, the page its card links to (the url get-product takes), its slug, its picture, its release date, the price the card shows in USD and the product's retail price. The card shows no price before a discount and no rating, review, stock line or delivery price, so these fields are null. Pass a tab id back as tab, and next_page back as page for the next 36; next_page is null after the last page. A collection GOAT does not have gives an error. Prices on GOAT are asks of sellers and change often.

- Site: goat.com
- Address: `reduck/goat.com/list_deals`
- Updated: 2026-12-10 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/goat.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/goat.com/list_deals
```

## Input

- `tab` (string, required): An id from tabs: sale for the Sale filter over the whole shop, or collection:<slug> for a collection read with the Sale filter, e.g. collection:winter-sale or a collection of the menu.
- `page` (integer, optional): The page of 36 products: next_page of the previous call.

## Output

- `tab` (string, required)
- `url` (string, required): The page of the tab: the search page or the collection page with the Sale filter.
- `page` (integer, required)
- `tabs` (array, required): The places to read deals in: sale, then each collection of the site's menu. Pass an id back as tab.
- `deals` (array, required): The products the Sale filter keeps, in the site's order.
- `total` (integer | null, required): The number of products of this tab, all pages together.
- `next_page` (integer | null, required): Pass it back as page; null after the last page.

## FAQ

### What does "List GOAT deals" do?

Lists the products GOAT (goat.com, US store) sells on sale, 36 at a time in the site's order. The tab sale reads the site's Sale filter over the whole shop; tabs gives the other places: each collection of the site's menu, read with the Sale filter. A seasonal sale collection can be read by its slug too, for example collection:winter-sale. Each deal has its name, the page its card links to (the url get-product takes), its slug, its picture, its release date, the price the card shows in USD and the product's retail price. The card shows no price before a discount and no rating, review, stock line or delivery price, so these fields are null. Pass a tab id back as tab, and next_page back as page for the next 36; next_page is null after the last page. A collection GOAT does not have gives an error. Prices on GOAT are asks of sellers and change often.

### How do I automatically list GOAT deals on goat.com?

Ask an AI agent connected to Reduck to run reduck/goat.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goat.com/list_deals

### Is there a goat.com API to list GOAT deals?

You do not need one. "List GOAT deals" drives the real goat.com pages in a browser, so it works whether or not goat.com offers an API for this.

### What information do I need to provide?

Required: tab. Optional: page.

### What does it return?

It returns tab, url, page, tabs, deals, total, next_page.

### Do I need to be logged in to goat.com?

No. It only uses pages of goat.com that are reachable without signing in.

### Does it change anything on goat.com, or only read data?

It only reads. It looks things up on goat.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/goat.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goat.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/goat.com/list_deals
