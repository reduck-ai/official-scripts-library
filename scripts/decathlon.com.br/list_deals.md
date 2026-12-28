# List Decathlon Brazil deals

Automatically list Decathlon Brazil deals on decathlon.com.br. List the products that Decathlon Brazil (decathlon.com.br, Portuguese site, prices in Brazilian reais) sells below their regular price, 24 a page, biggest discount first unless another order is asked. The default is Liquidação, the clearance page in the shop's menu. tabs lists the other deals pages the site has now: the clearance of each sport (Corrida, Ciclismo, Natação...), the last units, the buy more, pay less offers and the coupon offers; pass an id back as tab to read one. Each deal has its product id and link (Get Decathlon Brazil product takes either), name, brand, price as the card shows it first (price_note says "a vista" when it is the price paid at once by Pix), the price by card, the price before the discount, discount, cashback, badges, picture, seller, rating, review count, the free delivery line of the card and its sizes. A product of a coupon or a buy more, pay less offer can be at its regular price: its list_price is then null, and its badges or the tab's name give the offer. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. The pages change with the store's campaigns: a tab that does not exist is refused with the list of the current ones.

- Site: decathlon.com.br
- Address: `reduck/decathlon.com.br/list_deals`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.com.br/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.com.br/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs, for example liquidacao/corrida. Omit for Liquidação, the shop's clearance page.
- `sort` (string, optional): Sort order: discount (biggest first, the default), relevance, price_asc, price_desc, best_selling, newest.
- `limit` (integer, optional): Keep only the first products of the page.
- `cursor` (integer, optional): next_cursor of the previous page; 0 for the first.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `title` (string | null, required): The name the site gives the deals page.
- `currency` (string, required)
- `next_cursor` (integer | null, required): Pass it as cursor for the next page. Null on the last page.
- `total_results` (integer, required)

## FAQ

### What does "List Decathlon Brazil deals" do?

List the products that Decathlon Brazil (decathlon.com.br, Portuguese site, prices in Brazilian reais) sells below their regular price, 24 a page, biggest discount first unless another order is asked. The default is Liquidação, the clearance page in the shop's menu. tabs lists the other deals pages the site has now: the clearance of each sport (Corrida, Ciclismo, Natação...), the last units, the buy more, pay less offers and the coupon offers; pass an id back as tab to read one. Each deal has its product id and link (Get Decathlon Brazil product takes either), name, brand, price as the card shows it first (price_note says "a vista" when it is the price paid at once by Pix), the price by card, the price before the discount, discount, cashback, badges, picture, seller, rating, review count, the free delivery line of the card and its sizes. A product of a coupon or a buy more, pay less offer can be at its regular price: its list_price is then null, and its badges or the tab's name give the offer. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. The pages change with the store's campaigns: a tab that does not exist is refused with the list of the current ones.

### How do I automatically list Decathlon Brazil deals on decathlon.com.br?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.br/list_deals

### Is there a decathlon.com.br API to list Decathlon Brazil deals?

You do not need one. "List Decathlon Brazil deals" drives the real decathlon.com.br pages in a browser, so it works whether or not decathlon.com.br offers an API for this.

### What information do I need to provide?

Optional: tab, sort, limit, cursor.

### What does it return?

It returns tab, url, tabs, deals, title, currency, next_cursor, total_results.

### Do I need to be logged in to decathlon.com.br?

No. It only uses pages of decathlon.com.br that are reachable without signing in.

### Does it change anything on decathlon.com.br, or only read data?

It only reads. It looks things up on decathlon.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.com.br/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.com.br/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.com.br/list_deals
