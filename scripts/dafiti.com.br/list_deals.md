# List Dafiti deals

Automatically list Dafiti deals on dafiti.com.br. List the products that dafiti.com.br (Dafiti Brazil) sells below their regular price: its Outlet by default, or one of the promotion pages that the Outlet links to (half price, up to R$ 99, shoes up to 70% off, a brand's outlet...) given as tab. Returns one page of up to 36 products at a time, with the site's sort orders, filters and a price range: each deal's sku and link (Get Dafiti product takes either), name, brand, price in reais (price_note says "no Pix" when it is the price for that payment), the struck-through price, the discount, installments, pictures, seller, category, labels, average rating and review count. Returns the total count, whether a next page exists, the filters the list offers, and in tabs the promotion pages of the Outlet now, each with the id to pass back as tab. The promotion pages change with the site's campaigns: one that no longer exists is refused with cause "unknown_tab". Some of them can also list a product at its regular price: list_price is then null. A list with no product, or a page after the last one, returns an empty list.

- Site: dafiti.com.br
- Address: `reduck/dafiti.com.br/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dafiti.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/list_deals
```

## Input

- `tab` (string, optional): A promotion page, by the id from tabs of an earlier result, for example "promocao/geral/ate99". Without it, the Outlet.
- `page` (integer, optional): Page, up to 36 products a page.
- `sort` (string, optional): Sort order: popular (the default), novelty (newest), price_asc, price_desc, discount_desc (biggest discount).
- `limit` (integer, optional): Keep only the first products of the page.
- `filters` (array, optional): Filters as key:value, from the filters of an earlier result, for example "gender:feminino" or "size:38". Two values of one key widen the list, two keys narrow it.
- `max_price` (number, optional): Highest price, in reais.
- `min_price` (number, optional): Lowest price, in reais.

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

### What does "List Dafiti deals" do?

List the products that dafiti.com.br (Dafiti Brazil) sells below their regular price: its Outlet by default, or one of the promotion pages that the Outlet links to (half price, up to R$ 99, shoes up to 70% off, a brand's outlet...) given as tab. Returns one page of up to 36 products at a time, with the site's sort orders, filters and a price range: each deal's sku and link (Get Dafiti product takes either), name, brand, price in reais (price_note says "no Pix" when it is the price for that payment), the struck-through price, the discount, installments, pictures, seller, category, labels, average rating and review count. Returns the total count, whether a next page exists, the filters the list offers, and in tabs the promotion pages of the Outlet now, each with the id to pass back as tab. The promotion pages change with the site's campaigns: one that no longer exists is refused with cause "unknown_tab". Some of them can also list a product at its regular price: list_price is then null. A list with no product, or a page after the last one, returns an empty list.

### How do I automatically list Dafiti deals on dafiti.com.br?

Ask an AI agent connected to Reduck to run reduck/dafiti.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/list_deals

### Is there a dafiti.com.br API to list Dafiti deals?

You do not need one. "List Dafiti deals" drives the real dafiti.com.br pages in a browser, so it works whether or not dafiti.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit, filters, max_price, min_price.

### What does it return?

It returns tab, url, page, tabs, deals, filters, currency, total_count, has_next_page.

### Do I need to be logged in to dafiti.com.br?

No. It only uses pages of dafiti.com.br that are reachable without signing in.

### Does it change anything on dafiti.com.br, or only read data?

It only reads. It looks things up on dafiti.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dafiti.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dafiti.com.br/list_deals
