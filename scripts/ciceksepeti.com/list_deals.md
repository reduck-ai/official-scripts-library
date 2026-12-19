# List Çiçeksepeti deals

Automatically list Çiçeksepeti deals on ciceksepeti.com. List the discounted products of Çiçeksepeti (ciceksepeti.com, Türkiye): the site has no deals page, so this reads a main category of its menu with the site's own discounted-products filter. Without tab it reads the flowers category (cicek); tabs lists the categories of the menu, each with the id to pass back as tab. Each deal has its URL, name, price in Turkish lira, price before the discount, the discount label or the basket-discount text, picture, rating, review count and delivery line. One page of about 30 deals; has_next_page says when to stop. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: ciceksepeti.com
- Address: `reduck/ciceksepeti.com/list_deals`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ciceksepeti.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ciceksepeti.com/list_deals
```

## Input

- `tab` (string, optional): The category to read, as an id from tabs, e.g. "cicek", "hediye", "bonnyfood".
- `page` (integer, optional): Result page, about 30 deals a page.
- `sort` (string, optional): Sort order: 1 recommended (default), 2 price high to low, 3 price low to high, 7 most favourited, 8 most reviewed, 9 newest, 10 best selling.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)
- `message` (string | null, optional)

## FAQ

### What does "List Çiçeksepeti deals" do?

List the discounted products of Çiçeksepeti (ciceksepeti.com, Türkiye): the site has no deals page, so this reads a main category of its menu with the site's own discounted-products filter. Without tab it reads the flowers category (cicek); tabs lists the categories of the menu, each with the id to pass back as tab. Each deal has its URL, name, price in Turkish lira, price before the discount, the discount label or the basket-discount text, picture, rating, review count and delivery line. One page of about 30 deals; has_next_page says when to stop. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Çiçeksepeti deals on ciceksepeti.com?

Ask an AI agent connected to Reduck to run reduck/ciceksepeti.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ciceksepeti.com/list_deals

### Is there a ciceksepeti.com API to list Çiçeksepeti deals?

You do not need one. "List Çiçeksepeti deals" drives the real ciceksepeti.com pages in a browser, so it works whether or not ciceksepeti.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, title, message, currency, has_next_page.

### Do I need to be logged in to ciceksepeti.com?

No. It only uses pages of ciceksepeti.com that are reachable without signing in.

### Does it change anything on ciceksepeti.com, or only read data?

It only reads. It looks things up on ciceksepeti.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ciceksepeti.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ciceksepeti.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ciceksepeti.com/list_deals
