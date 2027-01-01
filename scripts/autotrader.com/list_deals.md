# List Autotrader (US) car deals

Automatically list Autotrader (US) car deals on autotrader.com. List the cars that sellers on Autotrader.com (United States) offer below an earlier or regular price, around a US ZIP code: new cars below their MSRP, and new, used or certified cars whose seller lowered the asking price ("Price Drop"). Autotrader has no page or filter for them, so this reads one results page of 25 cars of a section (tab) and returns only the reduced ones: a page can hold few or none, and has_next_page says when there are more pages to read. Each deal gives its listing id (for get-product), name, price, list_price (the MSRP or the previous asking price, as list_price_label says), the price drop as shown, Autotrader's price rating, picture, mileage and seller. Optional free text, make, and price rating narrow the section. Returns the sections in tabs.

- Site: autotrader.com
- Address: `reduck/autotrader.com/list_deals`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autotrader.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autotrader.com/list_deals
```

## Input

- `tab` (string, optional): The section to read, by its id from tabs.
- `make` (string, optional): Autotrader's code of a make, in capitals: "HONDA", "FORD".
- `page` (integer, optional): Page of the section, 25 cars each, reduced or not.
- `sort` (string, optional): Sort order of the section: relevance, derivedpriceASC (lowest price), derivedpriceDESC, distanceASC (closest), datelistedDESC (newest listing), mileageASC (lowest), yearDESC (newest car).
- `query` (string, optional): Free text, e.g. "honda civic". Autotrader also looks in the sellers' descriptions, so some other cars can appear.
- `zipCode` (string, optional): US ZIP code of the shopper, e.g. "60601". Without it, 10001 (New York).
- `price_rating` (array, optional): Only cars that Autotrader rates a good or a great price (used and certified cars).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `cars_on_page` (integer, required): The cars this page shows, reduced or not.
- `has_next_page` (boolean, required)
- `total_results` (integer, required): Reduced or not.
- `ships_to` (string | null, optional)

## FAQ

### What does "List Autotrader (US) car deals" do?

List the cars that sellers on Autotrader.com (United States) offer below an earlier or regular price, around a US ZIP code: new cars below their MSRP, and new, used or certified cars whose seller lowered the asking price ("Price Drop"). Autotrader has no page or filter for them, so this reads one results page of 25 cars of a section (tab) and returns only the reduced ones: a page can hold few or none, and has_next_page says when there are more pages to read. Each deal gives its listing id (for get-product), name, price, list_price (the MSRP or the previous asking price, as list_price_label says), the price drop as shown, Autotrader's price rating, picture, mileage and seller. Optional free text, make, and price rating narrow the section. Returns the sections in tabs.

### How do I automatically list Autotrader (US) car deals on autotrader.com?

Ask an AI agent connected to Reduck to run reduck/autotrader.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.com/list_deals

### Is there a autotrader.com API to list Autotrader (US) car deals?

You do not need one. "List Autotrader (US) car deals" drives the real autotrader.com pages in a browser, so it works whether or not autotrader.com offers an API for this.

### What information do I need to provide?

Optional: tab, make, page, sort, query, zipCode, price_rating.

### What does it return?

It returns tab, url, page, tabs, deals, currency, ships_to, cars_on_page, has_next_page, total_results.

### Do I need to be logged in to autotrader.com?

No. It only uses pages of autotrader.com that are reachable without signing in.

### Does it change anything on autotrader.com, or only read data?

It only reads. It looks things up on autotrader.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autotrader.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autotrader.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autotrader.com/list_deals
