# Get an Amazon.sg deal

Automatically get an Amazon.sg deal on amazon.sg. Get one Amazon.sg deal by its id (deal_id from List Amazon.sg deals or Get Amazon.sg product): its type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL), state, discount badge and deal label as Amazon writes them, end time when it counts down, percent claimed for lightning deals, and every product the deal covers, each with ASIN, name, URL, images, deal price and list price, rating and review count. Prices are pinned to a Singapore postcode. A deal that has ended or does not exist is refused with a message that says so. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

- Site: amazon.sg
- Address: `reduck/amazon.sg/get_deal`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.sg/get_deal`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.sg/get_deal
```

## Input

- `dealId` (string, required): The deal id, 8 hexadecimal characters, as deal_id in List Amazon.sg deals.
- `zipCode` (string, optional): Singapore postcode prices and availability are shown for. Default 018956.

## Output

- `url` (string, required): The deal page read.
- `deal_id` (string, required): Amazon's id for the deal.
- `products` (array, required): Every product of the deal.
- `ends_at` (string | null, optional): End of the deal's countdown, ISO 8601 in UTC. Null when the page shows none.
- `deal_type` (string | null, optional): Amazon's kind of deal: LIGHTNING_DEAL, BEST_DEAL or TOP_DEAL.
- `deal_label` (string | null, optional): The deal's label as the page writes it, or "Ends in" before a countdown.
- `deal_state` (string | null, optional): Amazon's state of the deal, for example AVAILABLE.
- `discount_label` (string | null, optional): The discount badge as the page writes it, for example "20% off".
- `percent_claimed` (number | null, optional): Share of a lightning deal already claimed, in percent.

## FAQ

### What does "Get an Amazon.sg deal" do?

Get one Amazon.sg deal by its id (deal_id from List Amazon.sg deals or Get Amazon.sg product): its type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL), state, discount badge and deal label as Amazon writes them, end time when it counts down, percent claimed for lightning deals, and every product the deal covers, each with ASIN, name, URL, images, deal price and list price, rating and review count. Prices are pinned to a Singapore postcode. A deal that has ended or does not exist is refused with a message that says so. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

### How do I automatically get an Amazon.sg deal on amazon.sg?

Ask an AI agent connected to Reduck to run reduck/amazon.sg/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sg/get_deal

### Is there a amazon.sg API to get an Amazon.sg deal?

You do not need one. "Get an Amazon.sg deal" drives the real amazon.sg pages in a browser, so it works whether or not amazon.sg offers an API for this.

### What information do I need to provide?

Required: dealId. Optional: zipCode.

### What does it return?

It returns url, deal_id, ends_at, products, deal_type, deal_label, deal_state, discount_label, percent_claimed.

### Do I need to be logged in to amazon.sg?

No. It only uses pages of amazon.sg that are reachable without signing in.

### Does it change anything on amazon.sg, or only read data?

It only reads. It looks things up on amazon.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.sg/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.sg/get_deal

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.sg/get_deal
