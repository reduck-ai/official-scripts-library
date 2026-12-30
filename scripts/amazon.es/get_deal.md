# Get an Amazon.es deal

Automatically get an Amazon.es deal on amazon.es. Get one Amazon.es deal with its type, discount, end time and every product it covers.

- Site: amazon.es
- Address: `reduck/amazon.es/get_deal`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## About

Give a deal id from List Amazon.es deals or Get Amazon.es product. For each product you get the title, link, deal price, list price, rating and review count. Lightning deals also show the percent claimed. A deal that has ended or does not exist is refused with a message. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.es/get_deal`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.es/get_deal
```

## Input

- `dealId` (string, required): The deal id, 8 hexadecimal characters, as deal_id in List Amazon.es deals.
- `zipCode` (string, optional): Spanish postcode prices and availability are shown for. Default 28001.

## Output

- `url` (string, required): The deals page of this deal, as Amazon opened it.
- `deal_id` (string, required): Amazon's id for the deal, as asked.
- `products` (array, required): Every product the deal covers, as its card shows it.
- `ends_at` (string | null, optional): End of the deal's countdown, ISO 8601 in UTC. Null when the page shows none.
- `deal_type` (string | null, optional): Amazon's kind of deal: LIGHTNING_DEAL, BEST_DEAL or TOP_DEAL.
- `deal_label` (string | null, optional): The deal's label as the page writes it, or "Ends in" before a countdown. Null when the page shows none.
- `deal_state` (string | null, optional): Amazon's state of the deal, for example AVAILABLE.
- `discount_label` (string | null, optional): The discount badge as the page writes it, for example "20% off".
- `percent_claimed` (number | null, optional): Share of a lightning deal already claimed, in percent. Null for other deals.

## FAQ

### What does "Get an Amazon.es deal" do?

Get one Amazon.es deal by its id (deal_id from List Amazon.es deals or Get Amazon.es product): its type (LIGHTNING_DEAL, BEST_DEAL, TOP_DEAL), state, discount badge and deal label as Amazon writes them, end time when it counts down, percent claimed for lightning deals, and every product the deal covers, each with ASIN, name, URL, images, deal price and list price, rating and review count. A deal card shows no delivery line: shipping_price and delivery are null. A deal that has ended or does not exist is refused with a message that says so. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

### How do I automatically get an Amazon.es deal on amazon.es?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get_deal

### Is there a amazon.es API to get an Amazon.es deal?

You do not need one. "Get an Amazon.es deal" drives the real amazon.es pages in a browser, so it works whether or not amazon.es offers an API for this.

### What information do I need to provide?

Required: dealId. Optional: zipCode.

### What does it return?

It returns url, deal_id, ends_at, products, deal_type, deal_label, deal_state, discount_label, percent_claimed.

### Do I need to be logged in to amazon.es?

No. It only uses pages of amazon.es that are reachable without signing in.

### Does it change anything on amazon.es, or only read data?

It only reads. It looks things up on amazon.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get_deal

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.es/get_deal
