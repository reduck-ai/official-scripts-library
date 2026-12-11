# List expert.de deals

Automatically list expert.de deals on expert.de. Lists the reduced products of one product category of expert.de, the German electronics shop: each product that shows a price before a discount (the manufacturer's recommended price), with its price, that price, the discount label, its brand, badges, availability, picture and link. The shop has no deals page and no filter of reduced products, so the deals places are the product categories of its menu, returned in tabs; pass a tab id to read that category, and page to read its next pages of 50 products. A category with no reduced product on that page returns deals empty.

- Site: expert.de
- Address: `reduck/expert.de/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/expert.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/expert.de/list_deals
```

## Input

- `tab` (string, optional): The id of a deals place from the tabs of an earlier call: a product category path such as "tv-audio/fernseher/lcd-led-fernseher". Omit it to read the first category of the menu.
- `page` (integer, optional): The page of the category to read, 50 products a page; page_count in the output says how many there are.

## Output

- `tab` (string, required): The id of the category read.
- `page` (integer, required)
- `tabs` (array, required): The deals places of the shop: the product categories of its menu.
- `deals` (array, required): The products of the page that show a price before a discount.
- `products_on_page` (integer, required): The number of products on the page read, reduced or not.
- `category` (string | null, optional): The name of the category, as its page shows it.
- `page_count` (integer | null, optional): The last page the pager of the category links to; null when the page has no pager.

## FAQ

### What does "List expert.de deals" do?

Lists the reduced products of one product category of expert.de, the German electronics shop: each product that shows a price before a discount (the manufacturer's recommended price), with its price, that price, the discount label, its brand, badges, availability, picture and link. The shop has no deals page and no filter of reduced products, so the deals places are the product categories of its menu, returned in tabs; pass a tab id to read that category, and page to read its next pages of 50 products. A category with no reduced product on that page returns deals empty.

### How do I automatically list expert.de deals on expert.de?

Ask an AI agent connected to Reduck to run reduck/expert.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/list_deals

### Is there a expert.de API to list expert.de deals?

You do not need one. "List expert.de deals" drives the real expert.de pages in a browser, so it works whether or not expert.de offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, page, tabs, deals, category, page_count, products_on_page.

### Do I need to be logged in to expert.de?

No. It only uses pages of expert.de that are reachable without signing in.

### Does it change anything on expert.de, or only read data?

It only reads. It looks things up on expert.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/expert.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/expert.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/expert.de/list_deals
