# Search Bang & Olufsen products

Automatically search Bang & Olufsen products on bang-olufsen.com. Find products of the Bang & Olufsen online shop (bang-olufsen.com: speakers, headphones, soundbars, televisions, accessories, and Reloved refurbished pieces) by words, in the store of Belgium by default or of the country given, with its prices and currency. The shop has no search box, so the words are compared with every product its categories list: name, color, summary, category, tags and article number. A product matches when it has every word that the catalogue knows; the other words are listed in ignored_words. Accents, capitals and plurals do not matter, and with a language other than English the words must be in that language. Returns, in the order of the shop's categories, each product's link (Get Bang & Olufsen product takes it), name, color, price, price before a discount, pictures, badges and its other variants with their prices. A Reloved product has the lowest price of its pieces (price_from), or no price and "Sold out" as its availability. The lists show no rating, stock or delivery line for the other products, so those fields are null; in_stock is the shop's own stock flag. The site has no postcode picker. An empty list means that no product matches.

- Site: bang-olufsen.com
- Address: `reduck/bang-olufsen.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bang-olufsen.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bang-olufsen.com/search-products
```

## Input

- `query` (string, required): The words to look for, for example "beoplay h100", "beosound a5 dark oak" or "portable speaker".
- `limit` (integer, optional): The most products to return. total gives the number of matches.
- `country` (string, optional): The country of the store to read and of the delivery, as its two-letter code (BE, FR, NL, GB, US…), from the site's country list; INT is its international site. A country without a store is refused.
- `category` (string, optional): Search in one category only, by its id from categories in the output, for example headphones or reloved-drops. The ids change with the language.
- `language` (string, optional): The language of the texts. A few stores have one language only: the site then opens that one, and language in the output says which.

## Output

- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `country` (string, required)
- `language` (string, required)
- `categories` (array, required): The categories of the store, with the id that category takes.
- `ignored_words` (array, required): Words of the query that no product of the catalogue has.

## FAQ

### What does "Search Bang & Olufsen products" do?

Find products of the Bang & Olufsen online shop (bang-olufsen.com: speakers, headphones, soundbars, televisions, accessories, and Reloved refurbished pieces) by words, in the store of Belgium by default or of the country given, with its prices and currency. The shop has no search box, so the words are compared with every product its categories list: name, color, summary, category, tags and article number. A product matches when it has every word that the catalogue knows; the other words are listed in ignored_words. Accents, capitals and plurals do not matter, and with a language other than English the words must be in that language. Returns, in the order of the shop's categories, each product's link (Get Bang & Olufsen product takes it), name, color, price, price before a discount, pictures, badges and its other variants with their prices. A Reloved product has the lowest price of its pieces (price_from), or no price and "Sold out" as its availability. The lists show no rating, stock or delivery line for the other products, so those fields are null; in_stock is the shop's own stock flag. The site has no postcode picker. An empty list means that no product matches.

### How do I automatically search Bang & Olufsen products on bang-olufsen.com?

Ask an AI agent connected to Reduck to run reduck/bang-olufsen.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bang-olufsen.com/search-products

### Is there a bang-olufsen.com API to search Bang & Olufsen products?

You do not need one. "Search Bang & Olufsen products" drives the real bang-olufsen.com pages in a browser, so it works whether or not bang-olufsen.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit, country, category, language.

### What does it return?

It returns items, query, total, country, language, categories, ignored_words.

### Do I need to be logged in to bang-olufsen.com?

No. It only uses pages of bang-olufsen.com that are reachable without signing in.

### Does it change anything on bang-olufsen.com, or only read data?

It only reads. It looks things up on bang-olufsen.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bang-olufsen.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bang-olufsen.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bang-olufsen.com/search-products
