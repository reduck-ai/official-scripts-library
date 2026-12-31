# List BYD Australia offers

Automatically list BYD Australia offers on bydautomotive.com.au. List the vehicles with a running offer on the Offers page of bydautomotive.com.au, such as a cashback on a new BYD. Each deal gives the variant, its link for get-product, the offer as the site writes it (badge, amount and what the amount is) with its conditions and dates, the picture, and the Drive Away Price of the vehicle for private registration in the state of ships_to, on-road fees included. A cashback is paid back after delivery: price does not include it, and list_price is null as the site strikes out no price. tabs lists the filters of the page (models, body types, powertrains): pass the id of one as tab to read it alone. zipCode, an Australian postcode, sets the state. When BYD runs no offer, deals is empty.

- Site: bydautomotive.com.au
- Address: `reduck/bydautomotive.com.au/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bydautomotive.com.au/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bydautomotive.com.au/list_deals
```

## Input

- `tab` (string, optional): The id of a filter of the offers page, from tabs. Leave it out for all the offers.
- `zipCode` (string, optional): An Australian postcode, such as 3000: it sets the state of the on-road fees.

## Output

- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `tab` (string | null, optional)

## FAQ

### What does "List BYD Australia offers" do?

List the vehicles with a running offer on the Offers page of bydautomotive.com.au, such as a cashback on a new BYD. Each deal gives the variant, its link for get-product, the offer as the site writes it (badge, amount and what the amount is) with its conditions and dates, the picture, and the Drive Away Price of the vehicle for private registration in the state of ships_to, on-road fees included. A cashback is paid back after delivery: price does not include it, and list_price is null as the site strikes out no price. tabs lists the filters of the page (models, body types, powertrains): pass the id of one as tab to read it alone. zipCode, an Australian postcode, sets the state. When BYD runs no offer, deals is empty.

### How do I automatically list BYD Australia offers on bydautomotive.com.au?

Ask an AI agent connected to Reduck to run reduck/bydautomotive.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bydautomotive.com.au/list_deals

### Is there a bydautomotive.com.au API to list BYD Australia offers?

You do not need one. "List BYD Australia offers" drives the real bydautomotive.com.au pages in a browser, so it works whether or not bydautomotive.com.au offers an API for this.

### What information do I need to provide?

Optional: tab, zipCode.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to bydautomotive.com.au?

No. It only uses pages of bydautomotive.com.au that are reachable without signing in.

### Does it change anything on bydautomotive.com.au, or only read data?

It only reads. It looks things up on bydautomotive.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bydautomotive.com.au/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bydautomotive.com.au/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bydautomotive.com.au/list_deals
