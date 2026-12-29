# Get an Amazon.de deal

Automatically get an Amazon.de deal on amazon.de. Get the details of one Amazon.de deal: type, discount, end time, percent claimed and each product with its deal price.

- Site: amazon.de
- Address: `reduck/amazon.de/get_deal`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## About

Give it a deal id from List Amazon.de deals or Get Amazon.de product. Use it to check a deal before you buy or to track a lightning deal. Each product has its title, link, image, deal price, list price, rating and review count. A deal that has ended or does not exist is refused with a clear message. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.de/get_deal`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.de/get_deal
```

## Input

- `dealId` (string, required): The deal id, 8 hexadecimal characters, as deal_id in List Amazon.de deals.
- `zipCode` (string, optional): German postcode prices and availability are shown for. Default 10115.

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

### What does "Get an Amazon.de deal" do?

Get one Amazon.de deal by its id (deal_id from List Amazon.de deals or Get Amazon.de product): its type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL), state, discount badge and deal label as Amazon writes them, end time when it counts down, percent claimed for lightning deals, and every product the deal covers, each with ASIN, name, URL, images, deal price and list price, rating and review count. A deal card shows no stock or delivery line: availability, delivery and shipping_price are null, and Get Amazon.de product gives them. A deal that has ended or does not exist is refused with a message that says so. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

### How do I automatically get an Amazon.de deal on amazon.de?

Ask an AI agent connected to Reduck to run reduck/amazon.de/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.de/get_deal

### Is there a amazon.de API to get an Amazon.de deal?

You do not need one. "Get an Amazon.de deal" drives the real amazon.de pages in a browser, so it works whether or not amazon.de offers an API for this.

### What information do I need to provide?

Required: dealId. Optional: zipCode.

### What does it return?

It returns url, deal_id, ends_at, products, deal_type, deal_label, deal_state, discount_label, percent_claimed.

### Do I need to be logged in to amazon.de?

No. It only uses pages of amazon.de that are reachable without signing in.

### Does it change anything on amazon.de, or only read data?

It only reads. It looks things up on amazon.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.de/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.de/get_deal

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.de/get_deal
