# List Gaming.Gen.TR deals

Automatically list Gaming.Gen.TR deals on gaming.gen.tr. List the products of Gaming.Gen.TR's campaign pages (the deals, sales and brand campaigns its home page banners lead to, such as Yıl Sonu Fırsatları), with each product's id, name, URL, price in Turkish lira, picture, rating, stock and the shop's price badge (for example "Son 30 günün en düşük fiyatı"). Returns the campaigns of the home page in tabs: pass one id back as tab to read that campaign; without it the script reads the campaign the home page's main banner shows first. A campaign page that only links to its own sections (systems, monitors, laptops) is read section by section, each product naming its section. The shop's cards show no price before the discount, so list_price is null. The campaigns change with the shop's sales; an empty list means the campaign page lists no product.

- Site: gaming.gen.tr
- Address: `reduck/gaming.gen.tr/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/gaming.gen.tr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/gaming.gen.tr/list_deals
```

## Input

- `tab` (string, optional): A campaign, by its id from tabs (for example yil-sonu-firsatlari-gaming-gen-trde/). Omit for the shop's current sale campaign.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `sections` (array, required): The section pages the campaign page links to, when it lists no product itself.

## FAQ

### What does "List Gaming.Gen.TR deals" do?

List the products of Gaming.Gen.TR's campaign pages (the deals, sales and brand campaigns its home page banners lead to, such as Yıl Sonu Fırsatları), with each product's id, name, URL, price in Turkish lira, picture, rating, stock and the shop's price badge (for example "Son 30 günün en düşük fiyatı"). Returns the campaigns of the home page in tabs: pass one id back as tab to read that campaign; without it the script reads the campaign the home page's main banner shows first. A campaign page that only links to its own sections (systems, monitors, laptops) is read section by section, each product naming its section. The shop's cards show no price before the discount, so list_price is null. The campaigns change with the shop's sales; an empty list means the campaign page lists no product.

### How do I automatically list Gaming.Gen.TR deals on gaming.gen.tr?

Ask an AI agent connected to Reduck to run reduck/gaming.gen.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gaming.gen.tr/list_deals

### Is there a gaming.gen.tr API to list Gaming.Gen.TR deals?

You do not need one. "List Gaming.Gen.TR deals" drives the real gaming.gen.tr pages in a browser, so it works whether or not gaming.gen.tr offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, sections.

### Do I need to be logged in to gaming.gen.tr?

No. It only uses pages of gaming.gen.tr that are reachable without signing in.

### Does it change anything on gaming.gen.tr, or only read data?

It only reads. It looks things up on gaming.gen.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/gaming.gen.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/gaming.gen.tr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/gaming.gen.tr/list_deals
