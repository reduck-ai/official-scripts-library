# List Cdiscount deals

Automatically list Cdiscount deals on cdiscount.com. List the products of a deals page of Cdiscount (cdiscount.com), one page of about 47 at a time, in the site's order. The default is Les imbattables, the shop's permanent selection of low prices; tabs lists the deals pages that Cdiscount's Promos page links to now (for example toys, fashion, wine or second-hand), and tab reads one of them by its id. Each deal has its sku and link (Get Cdiscount product takes the sku), title, picture, price and struck-through price before the discount in euros with what that price is, discount percentage, deal label (Promo, Bon plan) with its end time, the sales operations on it with their promo code, rating, review count, seller, condition and delivery line. The site also puts products with no struck-through price on these pages: their list_price is null, and their deal can be a promo code or a low price. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. The deals pages change with the shop's promotions: an unknown tab is refused with the list of the ones online. Texts are in French.

- Site: cdiscount.com
- Address: `reduck/cdiscount.com/list_deals`
- Updated: 2026-12-12 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdiscount.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdiscount.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Les imbattables, the shop's permanent selection of low prices.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string | null, required): The id of the deals page read. Null when Cdiscount links to no deals page now.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages that Cdiscount's Promos page links to now, in its order.
- `deals` (array, required): The products of the page, in the site's order, sponsored ones included.
- `title` (string | null, required): The title of the deals page, as Cdiscount writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Cdiscount states it.

## FAQ

### What does "List Cdiscount deals" do?

List the products of a deals page of Cdiscount (cdiscount.com), one page of about 47 at a time, in the site's order. The default is Les imbattables, the shop's permanent selection of low prices; tabs lists the deals pages that Cdiscount's Promos page links to now (for example toys, fashion, wine or second-hand), and tab reads one of them by its id. Each deal has its sku and link (Get Cdiscount product takes the sku), title, picture, price and struck-through price before the discount in euros with what that price is, discount percentage, deal label (Promo, Bon plan) with its end time, the sales operations on it with their promo code, rating, review count, seller, condition and delivery line. The site also puts products with no struck-through price on these pages: their list_price is null, and their deal can be a promo code or a low price. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. The deals pages change with the shop's promotions: an unknown tab is refused with the list of the ones online. Texts are in French.

### How do I automatically list Cdiscount deals on cdiscount.com?

Ask an AI agent connected to Reduck to run reduck/cdiscount.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdiscount.com/list_deals

### Is there a cdiscount.com API to list Cdiscount deals?

You do not need one. "List Cdiscount deals" drives the real cdiscount.com pages in a browser, so it works whether or not cdiscount.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to cdiscount.com?

No. It only uses pages of cdiscount.com that are reachable without signing in.

### Does it change anything on cdiscount.com, or only read data?

It only reads. It looks things up on cdiscount.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdiscount.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdiscount.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdiscount.com/list_deals
