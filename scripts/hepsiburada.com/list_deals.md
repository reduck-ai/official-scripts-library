# List Hepsiburada deals

Automatically list Hepsiburada deals on hepsiburada.com. List the deals of Hepsiburada (hepsiburada.com, Turkey) from its "Süper Fiyat, Süper Teklif" page (today the campaigns page): each deal's product_id for Get Hepsiburada product, name, brand, url, images, price, list_price (the struck-through price), currency, discount_label (for example "%10"), price_label (for example "Sepete özel", a price given in the basket), labels (for example "10 günün en düşük fiyatı"), rating and review_count, and the campaign tiles of the page (a category discount such as "Seçili Beyaz Eşyalarda: Sepette %10 Net İndirim", with its link). Returns the page's tabs (Tümü, Elektronik…); pass one as tab to read only its deals. Some deals show no struck-through price: list_price is then null. Cards show no stock or delivery line, so availability, delivery and shipping_price are null. Prices are in Turkish lira, text in Turkish.

- Site: hepsiburada.com
- Address: `reduck/hepsiburada.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hepsiburada.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hepsiburada.com/list_deals
```

## Input

- `tab` (string, optional): A tab of the deals page, by its id from tabs (for example Elektronik). Omit for all the deals (the page's first tab).

## Output

- `tab` (string | null, required)
- `url` (string, required): The page the deals were read from.
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `campaigns` (array, required): The campaign tiles of the page: a discount on a range of products, with its own page.

## FAQ

### What does "List Hepsiburada deals" do?

List the deals of Hepsiburada (hepsiburada.com, Turkey) from its "Süper Fiyat, Süper Teklif" page (today the campaigns page): each deal's product_id for Get Hepsiburada product, name, brand, url, images, price, list_price (the struck-through price), currency, discount_label (for example "%10"), price_label (for example "Sepete özel", a price given in the basket), labels (for example "10 günün en düşük fiyatı"), rating and review_count, and the campaign tiles of the page (a category discount such as "Seçili Beyaz Eşyalarda: Sepette %10 Net İndirim", with its link). Returns the page's tabs (Tümü, Elektronik…); pass one as tab to read only its deals. Some deals show no struck-through price: list_price is then null. Cards show no stock or delivery line, so availability, delivery and shipping_price are null. Prices are in Turkish lira, text in Turkish.

### How do I automatically list Hepsiburada deals on hepsiburada.com?

Ask an AI agent connected to Reduck to run reduck/hepsiburada.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hepsiburada.com/list_deals

### Is there a hepsiburada.com API to list Hepsiburada deals?

You do not need one. "List Hepsiburada deals" drives the real hepsiburada.com pages in a browser, so it works whether or not hepsiburada.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, currency, campaigns.

### Do I need to be logged in to hepsiburada.com?

No. It only uses pages of hepsiburada.com that are reachable without signing in.

### Does it change anything on hepsiburada.com, or only read data?

It only reads. It looks things up on hepsiburada.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hepsiburada.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hepsiburada.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hepsiburada.com/list_deals
