# List Época Cosméticos deals

Automatically list Época Cosméticos deals on epocacosmeticos.com.br. List the products that epocacosmeticos.com.br (Época Cosméticos, the Brazilian beauty store) sells now below their regular price, 16 a page, biggest discount first unless another order is asked. Without a tab, it reads the store's campaign of the day (Campanha do dia). tabs lists the other places: the collections its home page puts forward now, and each department (Perfumes, Cabelos, Maquiagem, Skincare...), with the id to pass back as tab. Each deal has its product id and link (Get Época Cosméticos product takes either), name, brand, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, installments, picture, rating and review count. A place can also hold products at their regular price or out of stock, which come after the reduced ones in the default order: list_price is null on them, and price too when out of stock. Campaigns change often: a tab that no longer exists is refused with the current ones. A place with no product returns an empty list.

- Site: epocacosmeticos.com.br
- Address: `reduck/epocacosmeticos.com.br/list_deals`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/epocacosmeticos.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/epocacosmeticos.com.br/list_deals
```

## Input

- `tab` (string, optional): A deals place, by the id from tabs of an earlier result, for example "perfumes". Without it, the campaign of the day.
- `page` (integer, optional): Page, 16 products a page.
- `sort` (string, optional): Sort order: discount (biggest first, the default), relevance, price_desc, price_asc, best_selling, newest.
- `limit` (integer, optional): Keep only the first products of the page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)

## FAQ

### What does "List Época Cosméticos deals" do?

List the products that epocacosmeticos.com.br (Época Cosméticos, the Brazilian beauty store) sells now below their regular price, 16 a page, biggest discount first unless another order is asked. Without a tab, it reads the store's campaign of the day (Campanha do dia). tabs lists the other places: the collections its home page puts forward now, and each department (Perfumes, Cabelos, Maquiagem, Skincare...), with the id to pass back as tab. Each deal has its product id and link (Get Época Cosméticos product takes either), name, brand, price in reais (the highlighted one, the Pix price when there is one), price before the discount, discount, installments, picture, rating and review count. A place can also hold products at their regular price or out of stock, which come after the reduced ones in the default order: list_price is null on them, and price too when out of stock. Campaigns change often: a tab that no longer exists is refused with the current ones. A place with no product returns an empty list.

### How do I automatically list Época Cosméticos deals on epocacosmeticos.com.br?

Ask an AI agent connected to Reduck to run reduck/epocacosmeticos.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epocacosmeticos.com.br/list_deals

### Is there a epocacosmeticos.com.br API to list Época Cosméticos deals?

You do not need one. "List Época Cosméticos deals" drives the real epocacosmeticos.com.br pages in a browser, so it works whether or not epocacosmeticos.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, limit.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_count, has_next_page.

### Do I need to be logged in to epocacosmeticos.com.br?

No. It only uses pages of epocacosmeticos.com.br that are reachable without signing in.

### Does it change anything on epocacosmeticos.com.br, or only read data?

It only reads. It looks things up on epocacosmeticos.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/epocacosmeticos.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/epocacosmeticos.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/epocacosmeticos.com.br/list_deals
