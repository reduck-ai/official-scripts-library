# List Decathlon Türkiye deals

Automatically list Decathlon Türkiye deals on decathlon.com.tr. List the products of a deals page of Decathlon Türkiye (decathlon.com.tr, Turkish site, prices in Turkish lira), 40 at a time, in the site's order. The default is Fırsatlar, the shop's deals page in its menu. tabs lists the deals pages the site links (for example İndirimli Kadın Ürünleri, Ayakkabı İndirimleri, Fitness İndirimleri), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Türkiye product takes the link), title, brand, picture, price and the price before the discount in lira, the discount, the dates of the promotion and the lowest earlier price as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Turkish.

- Site: decathlon.com.tr
- Address: `reduck/decathlon.com.tr/list_deals`
- Updated: 2026-12-24 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.com.tr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.com.tr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs (for example deals/ayakkabi-indirimleri). Omit for Fırsatlar, the shop's deals page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages the site links now, Fırsatlar first.
- `deals` (array, required): The products of the page, in the site's order.
- `title` (string | null, required): The title of the deals page, as Decathlon writes it.
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer | null, required): Number of products of the deals page, as Decathlon states it.

## FAQ

### What does "List Decathlon Türkiye deals" do?

List the products of a deals page of Decathlon Türkiye (decathlon.com.tr, Turkish site, prices in Turkish lira), 40 at a time, in the site's order. The default is Fırsatlar, the shop's deals page in its menu. tabs lists the deals pages the site links (for example İndirimli Kadın Ürünleri, Ayakkabı İndirimleri, Fitness İndirimleri), and tab reads one of them by its id. Each deal has its sku id and link (Get Decathlon Türkiye product takes the link), title, brand, picture, price and the price before the discount in lira, the discount, the dates of the promotion and the lowest earlier price as Decathlon writes them, badges, rating, review count, seller, condition, availability and delivery lines. A product the page shows with no price before a discount has list_price null. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist is refused with an error that says so. Texts are in Turkish.

### How do I automatically list Decathlon Türkiye deals on decathlon.com.tr?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.tr/list_deals

### Is there a decathlon.com.tr API to list Decathlon Türkiye deals?

You do not need one. "List Decathlon Türkiye deals" drives the real decathlon.com.tr pages in a browser, so it works whether or not decathlon.com.tr offers an API for this.

### What information do I need to provide?

Optional: tab, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_results.

### Do I need to be logged in to decathlon.com.tr?

No. It only uses pages of decathlon.com.tr that are reachable without signing in.

### Does it change anything on decathlon.com.tr, or only read data?

It only reads. It looks things up on decathlon.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.tr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.com.tr/list_deals
