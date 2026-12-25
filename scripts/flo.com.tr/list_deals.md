# List FLO deals

Automatically list FLO deals on flo.com.tr. List the deals of FLO (flo.com.tr), the Turkish shop for shoes, clothing and bags, one page of up to 24 at a time: name, brand, link, price in Turkish lira, price before the discount, discount and campaign labels, pictures, badges, sizes with their stock, rating, review count and delivery line. Without a tab it reads the shop's outlet, whose products are reduced. tabs lists the outlet and the campaigns that run now, with their dates and conditions; pass the id of one as tab to read its products. In a campaign such as "70% off the second product", a product can have no price before the discount: list_price is then null and promotion gives the campaign. Pass next_cursor back as cursor for the next page; it is null on the last one. price is the price to pay as the card shows it: price_label is "Sepette" when it applies in the cart.

- Site: flo.com.tr
- Address: `reduck/flo.com.tr/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flo.com.tr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flo.com.tr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for the outlet.
- `sort` (string, optional): Sort order: best sellers, most favourited, most reviewed, newest, highest price, lowest price, highest discount. Omit for the shop's recommended order.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.

## Output

- `tab` (string, required): The id of the deals page that was read.
- `url` (string, required)
- `tabs` (array, required): The outlet, then the campaigns that run now.
- `deals` (array, required)
- `next_cursor` (integer | null, required)
- `total_products` (integer | null, required): The number of products the shop counts on this deals page, all pages together.
- `title` (string | null, optional): The heading of the deals page.

## FAQ

### What does "List FLO deals" do?

List the deals of FLO (flo.com.tr), the Turkish shop for shoes, clothing and bags, one page of up to 24 at a time: name, brand, link, price in Turkish lira, price before the discount, discount and campaign labels, pictures, badges, sizes with their stock, rating, review count and delivery line. Without a tab it reads the shop's outlet, whose products are reduced. tabs lists the outlet and the campaigns that run now, with their dates and conditions; pass the id of one as tab to read its products. In a campaign such as "70% off the second product", a product can have no price before the discount: list_price is then null and promotion gives the campaign. Pass next_cursor back as cursor for the next page; it is null on the last one. price is the price to pay as the card shows it: price_label is "Sepette" when it applies in the cart.

### How do I automatically list FLO deals on flo.com.tr?

Ask an AI agent connected to Reduck to run reduck/flo.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flo.com.tr/list_deals

### Is there a flo.com.tr API to list FLO deals?

You do not need one. "List FLO deals" drives the real flo.com.tr pages in a browser, so it works whether or not flo.com.tr offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, next_cursor, total_products.

### Do I need to be logged in to flo.com.tr?

No. It only uses pages of flo.com.tr that are reachable without signing in.

### Does it change anything on flo.com.tr, or only read data?

It only reads. It looks things up on flo.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flo.com.tr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flo.com.tr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flo.com.tr/list_deals
