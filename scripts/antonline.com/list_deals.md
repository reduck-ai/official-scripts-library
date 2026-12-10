# List antonline.com deals

Automatically list antonline.com deals on antonline.com. List the products antonline.com sells below their regular price. By default it reads the Deal of the Day page; tab picks another deals or sale page by its id from tabs (for example a seasonal sale page linked from the home page). With category, it reads one page of a category listing (for example Computers/Computer_Systems/Notebooks, 20 products per page) and returns every product of that page: the reduced ones carry their MSRP and the saving. Each product has its id, URL, title, image, price, MSRP, the "Save" amount as the site writes it, badges and key features; the price is null when the site shows it only once the item is in the cart. Returns the deals tabs the site links now; an unknown tab is refused with the list. Tabs change with the site's sales, and a deals page can hold a single product.

- Site: antonline.com
- Address: `reduck/antonline.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/antonline.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/antonline.com/list_deals
```

## Input

- `tab` (string, optional): A deals or sale page by its id from tabs of an earlier call (for example deal-of-the-day). Omit for the Deal of the Day page. Not with category.
- `page` (integer, optional): Page of the category listing, from 1 (20 products per page). Only with category.
- `category` (string, optional): A category listing of antonline.com by its path, as in its URL (for example Computers/Computer_Systems/Notebooks or Video_Electronics/LCD_TVs); a full category URL is also accepted. The products of that page shown below their MSRP are returned. Not with tab.

## Output

- `url` (string, required): The page the deals were read from.
- `tabs` (array, required): The deals and sale pages the site links now; pass an id back as tab.
- `deals` (array, required): The products of the page, in its order. On a deals tab they are the deals; on a category, every product of the page, and the reduced ones are those with an MSRP and a discount_label.
- `tab` (string | null, optional): The deals tab read, or null for a category.
- `page` (integer | null, optional): Page of the category listing read, or null for a tab.
- `category` (string | null, optional): The category path read, or null for a tab.
- `has_next_page` (boolean, optional): True when the category listing has a page after this one.
- `total_products` (integer | null, optional): Products in the category, as the listing counts them; null for a tab.
- `products_on_page` (integer, optional): Products the page shows.

## FAQ

### What does "List antonline.com deals" do?

List the products antonline.com sells below their regular price. By default it reads the Deal of the Day page; tab picks another deals or sale page by its id from tabs (for example a seasonal sale page linked from the home page). With category, it reads one page of a category listing (for example Computers/Computer_Systems/Notebooks, 20 products per page) and returns every product of that page: the reduced ones carry their MSRP and the saving. Each product has its id, URL, title, image, price, MSRP, the "Save" amount as the site writes it, badges and key features; the price is null when the site shows it only once the item is in the cart. Returns the deals tabs the site links now; an unknown tab is refused with the list. Tabs change with the site's sales, and a deals page can hold a single product.

### How do I automatically list antonline.com deals on antonline.com?

Ask an AI agent connected to Reduck to run reduck/antonline.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/list_deals

### Is there a antonline.com API to list antonline.com deals?

You do not need one. "List antonline.com deals" drives the real antonline.com pages in a browser, so it works whether or not antonline.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, category.

### What does it return?

It returns tab, url, page, tabs, deals, category, has_next_page, total_products, products_on_page.

### Do I need to be logged in to antonline.com?

No. It only uses pages of antonline.com that are reachable without signing in.

### Does it change anything on antonline.com, or only read data?

It only reads. It looks things up on antonline.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/antonline.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/antonline.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/antonline.com/list_deals
