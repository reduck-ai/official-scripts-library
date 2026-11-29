# Get Trovaprezzi price history

Automatically get Trovaprezzi price history on trovaprezzi.it. Get the price history Trovaprezzi.it shows for one product, by the link of its product page (from Search Trovaprezzi products). Returns the product title and category, the lowest price on the page now and the number of offers, and the lowest price of each day of the last 6 months in euros, oldest first, which is the only period the site shows. The statistics give the figures of the chart's detail view: average price of the 6 months, highest and lowest price, and yesterday's price, each null when the site does not show it. Trovaprezzi leaves the prices of some shops out of its history when they ask it to. A link that is not a Trovaprezzi product page fails with a message that says so.

- Site: trovaprezzi.it
- Address: `reduck/trovaprezzi.it/get_price_history`
- Updated: 2026-11-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/trovaprezzi.it/get_price_history`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/trovaprezzi.it/get_price_history
```

## Input

- `product_url` (string, required): Link of a Trovaprezzi product page, as Search Trovaprezzi products returns it in product_url or products[].url, for example https://www.trovaprezzi.it/cellulari/prezzi-scheda-prodotto/samsung_galaxy_a57.

## Output

- `url` (string, required)
- `site` (string, required)
- `title` (string | null, required)
- `period` (string, required): Always 6M: the site shows the last 6 months.
- `points` (array, required): The lowest price of each day, oldest first. Empty when the site has no history for the product.
- `statistics` (object | null, required): The figures of the chart's detail view. Null when the page has no detail view.
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `offer_count` (integer | null, optional)
- `lowest_price_now` (number | null, optional): Lowest offer on the product page now.

## FAQ

### What does "Get Trovaprezzi price history" do?

Get the price history Trovaprezzi.it shows for one product, by the link of its product page (from Search Trovaprezzi products). Returns the product title and category, the lowest price on the page now and the number of offers, and the lowest price of each day of the last 6 months in euros, oldest first, which is the only period the site shows. The statistics give the figures of the chart's detail view: average price of the 6 months, highest and lowest price, and yesterday's price, each null when the site does not show it. Trovaprezzi leaves the prices of some shops out of its history when they ask it to. A link that is not a Trovaprezzi product page fails with a message that says so.

### How do I automatically get Trovaprezzi price history on trovaprezzi.it?

Ask an AI agent connected to Reduck to run reduck/trovaprezzi.it/get_price_history, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trovaprezzi.it/get_price_history

### Is there a trovaprezzi.it API to get Trovaprezzi price history?

You do not need one. "Get Trovaprezzi price history" drives the real trovaprezzi.it pages in a browser, so it works whether or not trovaprezzi.it offers an API for this.

### What information do I need to provide?

Required: product_url.

### What does it return?

It returns url, site, title, period, points, category, currency, statistics, offer_count, lowest_price_now.

### Do I need to be logged in to trovaprezzi.it?

No. It only uses pages of trovaprezzi.it that are reachable without signing in.

### Does it change anything on trovaprezzi.it, or only read data?

It only reads. It looks things up on trovaprezzi.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/trovaprezzi.it/get_price_history, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/trovaprezzi.it/get_price_history

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/trovaprezzi.it/get_price_history
