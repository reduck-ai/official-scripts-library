# List AutoPower.bg deals

Automatically list AutoPower.bg deals on autopower.bg. List the car parts AutoPower.bg sells now below their regular price. The store groups its promotions by part category (brake pads, shock absorbers, batteries and about 50 more) and lists products only for one car, so a call reads one category for one car. tab chooses the category by its id from tabs, which also gives the store's discount label for each; without it, the first category of the promotions page is read. car chooses the car: by default a VW Golf 5 1.9 TDI, 105 hp. To use another car, pass an id from makes as car, then an id from cars, and again (make, model, body, engine) until cars is empty: deals are listed only for an engine, and an engine id works with every tab. Each deal has its name, link, id, brand, price in euros with VAT, price before the discount, discount label, saving, picture, fitting position and technical details. When the category has no reduced part for the car, deals is empty; products_total says how many parts it lists in all. The store shows no stock, delivery, rating or coupon in these lists: those fields are null. An unknown tab or car is refused.

- Site: autopower.bg
- Address: `reduck/autopower.bg/list_deals`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autopower.bg/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autopower.bg/list_deals
```

## Input

- `car` (string, optional): The car to list parts for, by its id from makes or cars: an engine (d19643) lists deals; a make (vw), a model (vw-golf) or a body (z2201) lists the next choices in cars. Default d19643, VW Golf 5 (1K1) 1.9 TDI, 105 hp.
- `tab` (string, optional): A promotion category, by its id from tabs (for example nakladki, brake pads). Omit for the first category of the promotions page.
- `limit` (integer, optional): The most deals to return.

## Output

- `car` (string, required)
- `tab` (string, required)
- `url` (string, required)
- `cars` (array, required): The next choices under car. Empty when car is an engine.
- `tabs` (array, required)
- `deals` (array, required)
- `makes` (array, required): The car makes, to choose another car from.
- `heading` (string | null, optional): The heading of the page read, which names the category and the car.
- `complete` (boolean, optional): False when limit cut the deals, or when car is not an engine yet.
- `deals_total` (integer | null, optional): The reduced parts the page lists for this car. Null when car is not an engine yet.
- `empty_notice` (string | null, optional): The store's own line when it has no part of this category for the car.
- `products_total` (integer | null, optional): All the parts the page lists for this car, reduced or not. Null when car is not an engine yet.

## FAQ

### What does "List AutoPower.bg deals" do?

List the car parts AutoPower.bg sells now below their regular price. The store groups its promotions by part category (brake pads, shock absorbers, batteries and about 50 more) and lists products only for one car, so a call reads one category for one car. tab chooses the category by its id from tabs, which also gives the store's discount label for each; without it, the first category of the promotions page is read. car chooses the car: by default a VW Golf 5 1.9 TDI, 105 hp. To use another car, pass an id from makes as car, then an id from cars, and again (make, model, body, engine) until cars is empty: deals are listed only for an engine, and an engine id works with every tab. Each deal has its name, link, id, brand, price in euros with VAT, price before the discount, discount label, saving, picture, fitting position and technical details. When the category has no reduced part for the car, deals is empty; products_total says how many parts it lists in all. The store shows no stock, delivery, rating or coupon in these lists: those fields are null. An unknown tab or car is refused.

### How do I automatically list AutoPower.bg deals on autopower.bg?

Ask an AI agent connected to Reduck to run reduck/autopower.bg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autopower.bg/list_deals

### Is there a autopower.bg API to list AutoPower.bg deals?

You do not need one. "List AutoPower.bg deals" drives the real autopower.bg pages in a browser, so it works whether or not autopower.bg offers an API for this.

### What information do I need to provide?

Optional: car, tab, limit.

### What does it return?

It returns car, tab, url, cars, tabs, deals, makes, heading, complete, deals_total, empty_notice, products_total.

### Do I need to be logged in to autopower.bg?

No. It only uses pages of autopower.bg that are reachable without signing in.

### Does it change anything on autopower.bg, or only read data?

It only reads. It looks things up on autopower.bg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autopower.bg/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autopower.bg/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autopower.bg/list_deals
