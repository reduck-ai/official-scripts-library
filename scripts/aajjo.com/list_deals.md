# List Aajjo deals

Automatically list Aajjo deals on aajjo.com. List the products that Aajjo.com, an Indian marketplace of manufacturers and suppliers, sells below an earlier price: those its listings show with a price struck through. The site has no sale page and no discount filter, so the deals are read from its product types. Without tab, one call reads 8 of the product types that the home page features, in its order (read_tabs names them), and next_cursor goes on with the next 8. With tab, the id of a product type from tabs, it reads that type alone, 50 suppliers a page. Each deal has its name, link, price in Indian rupees, price before the discount, discount, picture, rating, specifications and seller. Reductions are few: a page can have none, and deals is then empty; go on with next_cursor, which is null at the end. The site shows no delivery price, delivery date or number of ratings, so those fields are null.

- Site: aajjo.com
- Address: `reduck/aajjo.com/list_deals`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aajjo.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aajjo.com/list_deals
```

## Input

- `tab` (string, optional): A product type, by its id from tabs (for example deep-freezer/deep-freezer). Omit it to read the product types of the home page, a few a call.
- `cursor` (integer, optional): next_cursor of the previous call with the same tab; 0 for the first.

## Output

- `tab` (string | null, required)
- `url` (string, required)
- `tabs` (array, required): The product types that the home page features.
- `deals` (array, required): The reduced products, in page order. Empty when the listings read show none.
- `read_tabs` (array, required): The ids of the product types that this call read.
- `next_cursor` (integer | null, required)

## FAQ

### What does "List Aajjo deals" do?

List the products that Aajjo.com, an Indian marketplace of manufacturers and suppliers, sells below an earlier price: those its listings show with a price struck through. The site has no sale page and no discount filter, so the deals are read from its product types. Without tab, one call reads 8 of the product types that the home page features, in its order (read_tabs names them), and next_cursor goes on with the next 8. With tab, the id of a product type from tabs, it reads that type alone, 50 suppliers a page. Each deal has its name, link, price in Indian rupees, price before the discount, discount, picture, rating, specifications and seller. Reductions are few: a page can have none, and deals is then empty; go on with next_cursor, which is null at the end. The site shows no delivery price, delivery date or number of ratings, so those fields are null.

### How do I automatically list Aajjo deals on aajjo.com?

Ask an AI agent connected to Reduck to run reduck/aajjo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aajjo.com/list_deals

### Is there a aajjo.com API to list Aajjo deals?

You do not need one. "List Aajjo deals" drives the real aajjo.com pages in a browser, so it works whether or not aajjo.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, read_tabs, next_cursor.

### Do I need to be logged in to aajjo.com?

No. It only uses pages of aajjo.com that are reachable without signing in.

### Does it change anything on aajjo.com, or only read data?

It only reads. It looks things up on aajjo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aajjo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aajjo.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aajjo.com/list_deals
