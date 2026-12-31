# List Bang & Olufsen deals

Automatically list Bang & Olufsen deals on bang-olufsen.com. List the products that the Bang & Olufsen online shop (bang-olufsen.com) sells now below their regular price, in the store of Belgium by default or of the country given. Reads the shop's sale category when its menu has one, else all its categories, and returns the products shown with a price before a discount: link (Get Bang & Olufsen product takes it), name, color, price, price before the discount, percent off, pictures, badges and variants. tabs gives the categories of the store: pass the id of one as tab to read that one only. The shop is often without any reduced product: deals is then empty, and products_read says how many products were looked at. Reloved refurbished pieces are listed only when they are reduced too. The lists show no rating, stock or delivery line, so those fields are null.

- Site: bang-olufsen.com
- Address: `reduck/bang-olufsen.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bang-olufsen.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bang-olufsen.com/list_deals
```

## Input

- `tab` (string, optional): One category of the store, by its id from tabs, for example headphones. Omit for the sale category when the shop has one, else all categories. The ids change with the language.
- `country` (string, optional): The country of the store, as its two-letter code (BE, FR, NL, GB, US…), from the site's country list; INT is its international site. A country without a store is refused.
- `language` (string, optional): The language of the texts. A few stores have one language only: the site then opens that one, and language in the output says which.

## Output

- `tab` (string | null, required): The category read. Null when all were read.
- `tabs` (array, required)
- `deals` (array, required)
- `country` (string, required)
- `language` (string, required)
- `products_read` (integer, required)

## FAQ

### What does "List Bang & Olufsen deals" do?

List the products that the Bang & Olufsen online shop (bang-olufsen.com) sells now below their regular price, in the store of Belgium by default or of the country given. Reads the shop's sale category when its menu has one, else all its categories, and returns the products shown with a price before a discount: link (Get Bang & Olufsen product takes it), name, color, price, price before the discount, percent off, pictures, badges and variants. tabs gives the categories of the store: pass the id of one as tab to read that one only. The shop is often without any reduced product: deals is then empty, and products_read says how many products were looked at. Reloved refurbished pieces are listed only when they are reduced too. The lists show no rating, stock or delivery line, so those fields are null.

### How do I automatically list Bang & Olufsen deals on bang-olufsen.com?

Ask an AI agent connected to Reduck to run reduck/bang-olufsen.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bang-olufsen.com/list_deals

### Is there a bang-olufsen.com API to list Bang & Olufsen deals?

You do not need one. "List Bang & Olufsen deals" drives the real bang-olufsen.com pages in a browser, so it works whether or not bang-olufsen.com offers an API for this.

### What information do I need to provide?

Optional: tab, country, language.

### What does it return?

It returns tab, tabs, deals, country, language, products_read.

### Do I need to be logged in to bang-olufsen.com?

No. It only uses pages of bang-olufsen.com that are reachable without signing in.

### Does it change anything on bang-olufsen.com, or only read data?

It only reads. It looks things up on bang-olufsen.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bang-olufsen.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bang-olufsen.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bang-olufsen.com/list_deals
