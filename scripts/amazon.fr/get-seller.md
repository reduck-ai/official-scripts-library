# Get Amazon.fr seller profile and feedback

Automatically get Amazon.fr seller profile and feedback on amazon.fr. Look up an Amazon.fr seller: name, business address, description and ratings over time.

- Site: amazon.fr
- Address: `reduck/amazon.fr/get-seller`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## About

Give it the seller's id. You get the share of positive ratings and the ratings of the last 30 days, 90 days, 12 months and all time. Use it to check who you would really buy from before you order. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.fr/get-seller`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.fr/get-seller
```

## Input

- `sellerId` (string, required): Amazon seller ID, e.g. A294P4X9EWVXLJ. It appears in a product's "Sold by" link and in storefront URLs as the me= or seller= value.

## Output

- `url` (string, required)
- `seller_id` (string, required)
- `seller_name` (string, required)
- `about` (string | null, optional)
- `feedback` (object, optional)
- `logo_url` (string | null, optional)
- `storefront_url` (string | null, optional)
- `business_details` (array, optional)
- `positive_percent_12m` (integer | null, optional)
- `customer_service_phone` (string | null, optional)

## FAQ

### What does "Get Amazon.fr seller profile and feedback" do?

Look up an Amazon.fr marketplace seller by its seller ID and get the public profile: the seller's display name, logo, storefront link, self-written description, customer service phone, and the registered business name and address. You also get their feedback record by period (star rating and number of ratings over the last 30 days, 90 days, 12 months and lifetime) and the headline percentage of positive feedback. Useful for judging who you would actually be buying from before ordering. When Amazon refuses this browser, the run fails with cause "blocked": run it again from another browser.

### How do I automatically get Amazon.fr seller profile and feedback on amazon.fr?

Ask an AI agent connected to Reduck to run reduck/amazon.fr/get-seller, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.fr/get-seller

### Is there a amazon.fr API to get Amazon.fr seller profile and feedback?

You do not need one. "Get Amazon.fr seller profile and feedback" drives the real amazon.fr pages in a browser, so it works whether or not amazon.fr offers an API for this.

### What information do I need to provide?

Required: sellerId.

### What does it return?

It returns url, about, feedback, logo_url, seller_id, seller_name, storefront_url, business_details, positive_percent_12m, customer_service_phone.

### Do I need to be logged in to amazon.fr?

No. It only uses pages of amazon.fr that are reachable without signing in.

### Does it change anything on amazon.fr, or only read data?

It only reads. It looks things up on amazon.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.fr/get-seller, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.fr/get-seller

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.fr/get-seller
