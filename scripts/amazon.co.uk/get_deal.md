# Get an Amazon.co.uk deal

Automatically get an Amazon.co.uk deal on amazon.co.uk. Get one Amazon.co.uk deal with every product in it and its deal price.

- Site: amazon.co.uk
- Address: `reduck/amazon.co.uk/get_deal`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## About

Give the deal id from List Amazon.co.uk deals or Get Amazon.co.uk product. You get the deal type, state, discount, end time and, for lightning deals, the percent claimed. For each product you get the title, link, deal price, list price and rating. A deal that ended or does not exist is refused. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.co.uk/get_deal`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/get_deal
```

## Input

- `dealId` (string, required): The deal id, 8 hexadecimal characters, as deal_id in List Amazon.co.uk deals.
- `zipCode` (string, optional): UK postcode prices and availability are shown for. Default SW1A 1AA.

## Output

- `url` (string, required): The deal's page read.
- `deal_id` (string, required): Amazon's id for the deal: 8 hexadecimal characters.
- `ends_at` (string | null, required): End of the deal's countdown, ISO 8601 in UTC. Null when the page shows none.
- `products` (array, required): Every product the deal covers, as its cards show them.
- `deal_type` (string | null, required): Amazon's kind of deal: LIGHTNING_DEAL, BEST_DEAL or TOP_DEAL.
- `deal_label` (string | null, required): The deal's label as the page writes it, or "Ends in" before a countdown.
- `deal_state` (string | null, required): Amazon's state of the deal, for example AVAILABLE.
- `discount_label` (string | null, required): The discount badge as the page writes it, for example "20% off".
- `percent_claimed` (number | null, required): Share of a lightning deal already claimed, in percent.

## FAQ

### What does "Get an Amazon.co.uk deal" do?

Get one Amazon.co.uk deal by its id (deal_id from List Amazon.co.uk deals or Get Amazon.co.uk product): its type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL), state, discount badge and deal label as Amazon writes them, end time when it counts down, percent claimed for lightning deals, and every product the deal covers, each with ASIN, name, URL, images, deal price and list price, rating and review count. A deal card shows no stock or delivery line: availability, delivery and shipping_price are null, and Get Amazon.co.uk product gives them. A deal that has ended or does not exist is refused with a message that says so. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

### How do I automatically get an Amazon.co.uk deal on amazon.co.uk?

Ask an AI agent connected to Reduck to run reduck/amazon.co.uk/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/get_deal

### Is there a amazon.co.uk API to get an Amazon.co.uk deal?

You do not need one. "Get an Amazon.co.uk deal" drives the real amazon.co.uk pages in a browser, so it works whether or not amazon.co.uk offers an API for this.

### What information do I need to provide?

Required: dealId. Optional: zipCode.

### What does it return?

It returns url, deal_id, ends_at, products, deal_type, deal_label, deal_state, discount_label, percent_claimed.

### Do I need to be logged in to amazon.co.uk?

No. It only uses pages of amazon.co.uk that are reachable without signing in.

### Does it change anything on amazon.co.uk, or only read data?

It only reads. It looks things up on amazon.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.co.uk/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.co.uk/get_deal

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.co.uk/get_deal
