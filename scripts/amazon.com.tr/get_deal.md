# Get an Amazon.com.tr deal

Automatically get an Amazon.com.tr deal on amazon.com.tr. Get one Amazon.com.tr deal with its discount, end time and every product in it with prices.

- Site: amazon.com.tr
- Address: `reduck/amazon.com.tr/get_deal`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## About

Give it the deal id from a deal link or from the list_deals script. You get the deal's type, state, discount badge, end time and percent claimed, and each product with its price, list price, rating and brand. A deal with no product shown is refused. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.com.tr/get_deal`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.com.tr/get_deal
```

## Input

- `dealId` (string, required): The deal id: 8 hex characters, from an amazon.com.tr/deal/<id> link or deal_id in list_deals.

## Output

- `url` (string, required): The deal's page read.
- `deal_id` (string, required): Amazon's id for the deal.
- `products` (array, required): Every product of the deal.
- `ends_at` (string | null, optional): End of the deal's countdown, ISO 8601 in UTC. Null when the page shows none.
- `deal_type` (string | null, optional): Amazon's kind of deal: LIGHTNING_DEAL, BEST_DEAL or TOP_DEAL.
- `deal_label` (string | null, optional): The deal's label as the page writes it.
- `deal_state` (string | null, optional): Amazon's state of the deal, for example AVAILABLE.
- `discount_label` (string | null, optional): The discount badge as the page writes it.
- `percent_claimed` (number | null, optional): Share of a lightning deal already claimed, in percent.

## FAQ

### What does "Get an Amazon.com.tr deal" do?

Read one deal on Amazon.com.tr by its deal id (the 8-character id in an amazon.com.tr/deal/<id> link, or deal_id from list_deals): the deal's type, state, label as Amazon writes it, discount badge, end time and percent claimed, plus every product in it with ASIN, title, URL, image, deal price and list price with their labels, rating, review count and brand. A deal that Amazon shows no product for is refused. member_price is set on a deal that only Prime members get. It is equal to price, because the deal shows no other price, and member_price_label gives the words of the deal.

### How do I automatically get an Amazon.com.tr deal on amazon.com.tr?

Ask an AI agent connected to Reduck to run reduck/amazon.com.tr/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.tr/get_deal

### Is there a amazon.com.tr API to get an Amazon.com.tr deal?

You do not need one. "Get an Amazon.com.tr deal" drives the real amazon.com.tr pages in a browser, so it works whether or not amazon.com.tr offers an API for this.

### What information do I need to provide?

Required: dealId.

### What does it return?

It returns url, deal_id, ends_at, products, deal_type, deal_label, deal_state, discount_label, percent_claimed.

### Do I need to be logged in to amazon.com.tr?

No. It only uses pages of amazon.com.tr that are reachable without signing in.

### Does it change anything on amazon.com.tr, or only read data?

It only reads. It looks things up on amazon.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.com.tr/get_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.tr/get_deal

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.com.tr/get_deal
