# Get Amazon.es seller profile and feedback

Automatically get Amazon.es seller profile and feedback on amazon.es. Get an Amazon.es seller's profile and feedback scores by seller id.

- Site: amazon.es
- Address: `reduck/amazon.es/get-seller`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## About

Use it to check a marketplace seller before you buy. You get the display name, storefront, description, customer service phone and business details. You also get feedback for 30 days, 90 days, 12 months and lifetime. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.es/get-seller`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.es/get-seller
```

## Input

- `sellerId` (string, required): Amazon seller ID, from the Sold by link of a product or a storefront URL (me= or seller=).

## Output

- `url` (string, required)
- `seller_id` (string, required)
- `seller_name` (string | null, required): Display name; null when the seller page does not show one.
- `about` (string | null, optional)
- `feedback` (object, optional)
- `logo_url` (string | null, optional)
- `storefront_url` (string | null, optional)
- `business_details` (array, optional)
- `positive_percent_12m` (integer | null, optional)
- `customer_service_phone` (string | null, optional)

## FAQ

### What does "Get Amazon.es seller profile and feedback" do?

Look up an Amazon.es marketplace seller by seller ID: display name, storefront, description, customer service phone, registered business details, and feedback by period (30 days, 90 days, 12 months, lifetime) with the 12-month positive percentage. When Amazon refuses this browser, the run fails with cause "blocked": run it again from another browser.

### How do I automatically get Amazon.es seller profile and feedback on amazon.es?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get-seller, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get-seller

### Is there a amazon.es API to get Amazon.es seller profile and feedback?

You do not need one. "Get Amazon.es seller profile and feedback" drives the real amazon.es pages in a browser, so it works whether or not amazon.es offers an API for this.

### What information do I need to provide?

Required: sellerId.

### What does it return?

It returns url, about, feedback, logo_url, seller_id, seller_name, storefront_url, business_details, positive_percent_12m, customer_service_phone.

### Do I need to be logged in to amazon.es?

No. It only uses pages of amazon.es that are reachable without signing in.

### Does it change anything on amazon.es, or only read data?

It only reads. It looks things up on amazon.es and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.es/get-seller, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.es/get-seller

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.es/get-seller
