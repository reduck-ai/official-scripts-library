# Search DeFacto Türkiye products

Automatically search DeFacto Türkiye products on defacto.com.tr. Search products on defacto.com.tr, one page of 24 at a time, in the site's own sort orders. Each product gives its URL and id, name, the price to pay and the price before a discount (in TRY, as the card writes them), pictures, colour, the count of other colours, sizes and product code. Also returns the result count the site gives and whether a next page exists. DeFacto's search matches loosely, so even an odd query returns products. Pass page for the next page.

- Site: defacto.com.tr
- Address: `reduck/defacto.com.tr/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/defacto.com.tr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/defacto.com.tr/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the site's search box (for example tisort).
- `page` (integer, optional): The page of results, 24 products each.
- `sort` (string, optional): The site's sort orders: recommended (ÖNERİLEN), newest (Yeni Gelenler), best_selling (Çok Satanlar), price_desc (Fiyat Azalan), price_asc (Fiyat Artan), most_reviewed (En Çok Değerlendirilenler), most_favourited (En Favoriler).

## Output

- `url` (string, required)
- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string | null, optional)
- `has_next_page` (boolean | null, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search DeFacto Türkiye products" do?

Search products on defacto.com.tr, one page of 24 at a time, in the site's own sort orders. Each product gives its URL and id, name, the price to pay and the price before a discount (in TRY, as the card writes them), pictures, colour, the count of other colours, sizes and product code. Also returns the result count the site gives and whether a next page exists. DeFacto's search matches loosely, so even an odd query returns products. Pass page for the next page.

### How do I automatically search DeFacto Türkiye products on defacto.com.tr?

Ask an AI agent connected to Reduck to run reduck/defacto.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/defacto.com.tr/search-products

### Is there a defacto.com.tr API to search DeFacto Türkiye products?

You do not need one. "Search DeFacto Türkiye products" drives the real defacto.com.tr pages in a browser, so it works whether or not defacto.com.tr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to defacto.com.tr?

No. It only uses pages of defacto.com.tr that are reachable without signing in.

### Does it change anything on defacto.com.tr, or only read data?

It only reads. It looks things up on defacto.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/defacto.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/defacto.com.tr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/defacto.com.tr/search-products
