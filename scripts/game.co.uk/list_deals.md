# List GAME (game.co.uk) deals

Automatically list GAME (game.co.uk) deals on game.co.uk. List the reduced products of GAME UK (game.co.uk), from its SALE page or one of its sale and deals sections (Video game offers, PC Gaming SALE, Up to 30% Off…), 59 at a time, with GAME's sort orders. Each deal has its id, product id, URL, name, brand, format or variant, price, the price before the discount, the Frasers Plus member price when shown, badges such as "Up to 30% Off", and the picture, in pounds (GBP). Returns the total GAME counts, the sale and deals sections the page links to in tabs (pass one id back as tab), and next_page, null on the last page. Without tab it reads the main SALE page. Sections change with GAME's events.

- Site: game.co.uk
- Address: `reduck/game.co.uk/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/game.co.uk/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/game.co.uk/list_deals
```

## Input

- `tab` (string, optional): A sale or deals section by its id from tabs, such as sale/gaming or deals/30-off. Default: the main SALE page.
- `page` (integer, optional)
- `sort` (string, optional): rank = Most Popular, recent = New In, discountvalue_desc = Discount £ (High to Low), discountpercent_desc = Discount % (High To Low), price_asc, price_desc, brand_asc, brand_desc.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `page` (integer, optional)
- `title` (string | null, optional)
- `total` (number | null, optional)
- `currency` (string, optional)
- `next_page` (integer | null, optional)

## FAQ

### What does "List GAME (game.co.uk) deals" do?

List the reduced products of GAME UK (game.co.uk), from its SALE page or one of its sale and deals sections (Video game offers, PC Gaming SALE, Up to 30% Off…), 59 at a time, with GAME's sort orders. Each deal has its id, product id, URL, name, brand, format or variant, price, the price before the discount, the Frasers Plus member price when shown, badges such as "Up to 30% Off", and the picture, in pounds (GBP). Returns the total GAME counts, the sale and deals sections the page links to in tabs (pass one id back as tab), and next_page, null on the last page. Without tab it reads the main SALE page. Sections change with GAME's events.

### How do I automatically list GAME (game.co.uk) deals on game.co.uk?

Ask an AI agent connected to Reduck to run reduck/game.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/game.co.uk/list_deals

### Is there a game.co.uk API to list GAME (game.co.uk) deals?

You do not need one. "List GAME (game.co.uk) deals" drives the real game.co.uk pages in a browser, so it works whether or not game.co.uk offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, currency, next_page.

### Do I need to be logged in to game.co.uk?

No. It only uses pages of game.co.uk that are reachable without signing in.

### Does it change anything on game.co.uk, or only read data?

It only reads. It looks things up on game.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/game.co.uk/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/game.co.uk/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/game.co.uk/list_deals
