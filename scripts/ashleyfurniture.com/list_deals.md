# List Ashley Furniture deals

Automatically list Ashley Furniture deals on ashleyfurniture.com. List the products of a deals page of Ashley Furniture (ashleyfurniture.com), 30 a page: name, link, item number, price, regular price, picture, badge (for example clearance or hot buy), rating and review count. Without tab it reads the Clearance page. tabs lists every deals, clearance and outlet page of the store's menu, by room and by product type: pass an id back as tab. These pages change with the sales. Optional: sort order, price range and US ZIP code, as prices depend on the place. When the versions of a product have different prices, price is the lowest and price_max the highest, as the card shows them. A deals page can also hold a few products with no reduction: their list_price is null. deals is empty past the last page.

- Site: ashleyfurniture.com
- Address: `reduck/ashleyfurniture.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ashleyfurniture.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ashleyfurniture.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example deals/living-room. Default: clearance-furniture.
- `page` (integer, optional): Page of 30 products. has_next_page says when to stop.
- `sort` (string, optional): Sort order offered by the store. Default: the store's own order for the page.
- `zipCode` (string, optional): US ZIP code the prices are for. Default: the one the store gives the browser, else 10001.
- `maxPrice` (number, optional): Maximum price, in US dollars.
- `minPrice` (number, optional): Minimum price, in US dollars.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): The deals, clearance and outlet pages of the store's menu.
- `deals` (array, required)
- `title` (string | null, required)
- `currency` (string, required)
- `closest_store` (string | null, required): The store the page names for the ZIP code, for example "S Cicero Ave,Burbank".
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Ashley Furniture deals" do?

List the products of a deals page of Ashley Furniture (ashleyfurniture.com), 30 a page: name, link, item number, price, regular price, picture, badge (for example clearance or hot buy), rating and review count. Without tab it reads the Clearance page. tabs lists every deals, clearance and outlet page of the store's menu, by room and by product type: pass an id back as tab. These pages change with the sales. Optional: sort order, price range and US ZIP code, as prices depend on the place. When the versions of a product have different prices, price is the lowest and price_max the highest, as the card shows them. A deals page can also hold a few products with no reduction: their list_price is null. deals is empty past the last page.

### How do I automatically list Ashley Furniture deals on ashleyfurniture.com?

Ask an AI agent connected to Reduck to run reduck/ashleyfurniture.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ashleyfurniture.com/list_deals

### Is there a ashleyfurniture.com API to list Ashley Furniture deals?

You do not need one. "List Ashley Furniture deals" drives the real ashleyfurniture.com pages in a browser, so it works whether or not ashleyfurniture.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, zipCode, maxPrice, minPrice.

### What does it return?

It returns tab, url, page, tabs, deals, title, currency, closest_store, has_next_page, total_results.

### Do I need to be logged in to ashleyfurniture.com?

No. It only uses pages of ashleyfurniture.com that are reachable without signing in.

### Does it change anything on ashleyfurniture.com, or only read data?

It only reads. It looks things up on ashleyfurniture.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ashleyfurniture.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ashleyfurniture.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ashleyfurniture.com/list_deals
