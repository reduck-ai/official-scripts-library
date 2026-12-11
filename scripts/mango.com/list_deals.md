# List Mango deals

Automatically list Mango deals on mango.com. List the reduced products of a Mango shop (country and language, United States in English by default): the products of one category that the shop sells now below their previous price, each with its product id, color id, name, link, image, color, family, price, price before the discount, discount rate and currency. Mango has no deals page outside its sale seasons, so the places are the categories of a section's menu (women, men, teen, kids), returned in tabs; pass one id back as tab. Without tab, the section's "see all" category is read. A category is read one page of up to 100 products at a time: page through with page until has_next_page is false. A page with no reduced product returns deals empty. A code promotion that changes no product price is not a deal.

- Site: mango.com
- Address: `reduck/mango.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mango.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mango.com/list_deals
```

## Input

- `tab` (string, optional): A category id from tabs of an earlier call, for example women/dresses-and-jumpsuits/e6bb8705. Omit for the section's see-all category.
- `page` (integer, optional): Page of the category, 1-based, up to 100 products each. Stop when has_next_page is false.
- `country` (string, optional): Country code of the Mango shop, for example us, gb, fr, es.
- `section` (string, optional): Section of the shop whose categories are the tabs: women, men, teen, kids, home.
- `language` (string, optional): Language of the shop, for example en, fr, es.

## Output

- `tab` (string, required): Id of the category read.
- `page` (integer, required)
- `tabs` (array, required): The categories of the section's menu, to pass as tab.
- `deals` (array, required): The products of this page priced below their previous price, in the category's order.
- `country` (string, required)
- `section` (string, required)
- `language` (string, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)
- `tab_label` (string | null, optional): Name of the category, as the shop gives it.
- `total_items` (integer | null, optional): Number of product cards the category holds, as the shop counts them.
- `total_pages` (integer | null, optional)
- `items_scanned` (integer, optional)

## FAQ

### What does "List Mango deals" do?

List the reduced products of a Mango shop (country and language, United States in English by default): the products of one category that the shop sells now below their previous price, each with its product id, color id, name, link, image, color, family, price, price before the discount, discount rate and currency. Mango has no deals page outside its sale seasons, so the places are the categories of a section's menu (women, men, teen, kids), returned in tabs; pass one id back as tab. Without tab, the section's "see all" category is read. A category is read one page of up to 100 products at a time: page through with page until has_next_page is false. A page with no reduced product returns deals empty. A code promotion that changes no product price is not a deal.

### How do I automatically list Mango deals on mango.com?

Ask an AI agent connected to Reduck to run reduck/mango.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/list_deals

### Is there a mango.com API to list Mango deals?

You do not need one. "List Mango deals" drives the real mango.com pages in a browser, so it works whether or not mango.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, country, section, language.

### What does it return?

It returns tab, url, page, tabs, deals, country, section, language, tab_label, total_items, total_pages, has_next_page, items_scanned.

### Do I need to be logged in to mango.com?

No. It only uses pages of mango.com that are reachable without signing in.

### Does it change anything on mango.com, or only read data?

It only reads. It looks things up on mango.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mango.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mango.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mango.com/list_deals
