# List Boulanger deals

Automatically list Boulanger deals on boulanger.com. List the products of a promotions page of Boulanger (boulanger.com), one page of up to 40 at a time, in the site's order. Boulanger has one promotions page per category (washing machines, TV, smartphones, laptops and others): tabs lists the ones its menu links to now, and tab reads one of them by its id. The default is the first of the menu. Each deal has its id (Get Boulanger product takes it), name, link, images, price and struck-through list_price in euros with what that price is, discount badge, badges, offers with a condition (cashback, member discount, promo code), rating, review count, seller, condition, availability (the first delivery line of an option that can be had), delivery (the home delivery line), every delivery line in delivery_options, and shipping_price. The site also puts products with no struck-through price on these pages: their list_price is null, and their deal can be a promo code or a cashback. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in French. Boulanger refuses cloud browsers outside France at random: run it with browser "cloud", country "FR". When Boulanger refuses the browser, the run fails at once with the cause blocked: run it again from another browser.

- Site: boulanger.com
- Address: `reduck/boulanger.com/list_deals`
- Updated: 2026-12-17 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boulanger.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boulanger.com/list_deals
```

## Input

- `tab` (string, optional): A promotions page, by its id from tabs (for example promotion+tv). Omit for the first one of Boulanger's menu.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the promotions page read.
- `url` (string, required): The promotions page read.
- `tabs` (array, required): The promotions pages that Boulanger's menu links to now, in its order.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the promotions page, as Boulanger writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the promotions page, as Boulanger states it. Null past the last page.

## FAQ

### What does "List Boulanger deals" do?

List the products of a promotions page of Boulanger (boulanger.com), one page of up to 40 at a time, in the site's order. Boulanger has one promotions page per category (washing machines, TV, smartphones, laptops and others): tabs lists the ones its menu links to now, and tab reads one of them by its id. The default is the first of the menu. Each deal has its id (Get Boulanger product takes it), name, link, images, price and struck-through list_price in euros with what that price is, discount badge, badges, offers with a condition (cashback, member discount, promo code), rating, review count, seller, condition, availability (the first delivery line of an option that can be had), delivery (the home delivery line), every delivery line in delivery_options, and shipping_price. The site also puts products with no struck-through price on these pages: their list_price is null, and their deal can be a promo code or a cashback. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. An unknown tab is refused with the list of the ones online. Texts are in French. Boulanger refuses cloud browsers outside France at random: run it with browser "cloud", country "FR". When Boulanger refuses the browser, the run fails at once with the cause blocked: run it again from another browser.

### How do I automatically list Boulanger deals on boulanger.com?

Ask an AI agent connected to Reduck to run reduck/boulanger.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boulanger.com/list_deals

### Is there a boulanger.com API to list Boulanger deals?

You do not need one. "List Boulanger deals" drives the real boulanger.com pages in a browser, so it works whether or not boulanger.com offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to boulanger.com?

No. It only uses pages of boulanger.com that are reachable without signing in.

### Does it change anything on boulanger.com, or only read data?

It only reads. It looks things up on boulanger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boulanger.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boulanger.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boulanger.com/list_deals
