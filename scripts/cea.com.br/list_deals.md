# List C&A Brazil deals

Automatically list C&A Brazil deals on cea.com.br. List the products on cea.com.br's offers page (C&A Brazil, "Ofertas"), one page of up to 48 at a time, with the site's sort orders and filters: each product's id, link, name, brand, price and struck-through price in reais, pictures, labels and colors. Returns the total count, whether a next page exists, and in tabs the other offers pages of the site's menu (for example the dresses on offer, or a "3 por R$99" combo), each with the id to pass back as tab. Some of these other pages also list products with no struck-through price, such as a combo, where the saving is on several items together: list_price is then null. The offers pages change with the site's campaigns. A page after the last one returns an empty list.

- Site: cea.com.br
- Address: `reduck/cea.com.br/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cea.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cea.com.br/list_deals
```

## Input

- `tab` (string, optional): An offers page, by the id from tabs of an earlier result. Without it, the main offers page.
- `page` (integer, optional): Page, 48 products a page.
- `sort` (string, optional): Sort order: relevant (the default), newest, discountDESC (biggest discount), priceDESC, priceASC.
- `limit` (integer, optional): Keep only the first products of the page.
- `filters` (array, optional): Filters as key:value, from the filters of an earlier result, for example "Gênero:Feminino".

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List C&A Brazil deals" do?

List the products on cea.com.br's offers page (C&A Brazil, "Ofertas"), one page of up to 48 at a time, with the site's sort orders and filters: each product's id, link, name, brand, price and struck-through price in reais, pictures, labels and colors. Returns the total count, whether a next page exists, and in tabs the other offers pages of the site's menu (for example the dresses on offer, or a "3 por R$99" combo), each with the id to pass back as tab. Some of these other pages also list products with no struck-through price, such as a combo, where the saving is on several items together: list_price is then null. The offers pages change with the site's campaigns. A page after the last one returns an empty list.

### How do I automatically list C&A Brazil deals on cea.com.br?

Ask an AI agent connected to Reduck to run reduck/cea.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cea.com.br/list_deals

### Is there a cea.com.br API to list C&A Brazil deals?

You do not need one. "List C&A Brazil deals" drives the real cea.com.br pages in a browser, so it works whether or not cea.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, filters.

### What does it return?

It returns tab, url, page, tabs, deals, filters, currency, total_count, has_next_page.

### Do I need to be logged in to cea.com.br?

No. It only uses pages of cea.com.br that are reachable without signing in.

### Does it change anything on cea.com.br, or only read data?

It only reads. It looks things up on cea.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cea.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cea.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cea.com.br/list_deals
