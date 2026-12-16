# Get Slickdeals deal

Automatically get Slickdeals deal on slickdeals.net. Get one Slickdeals deal with its price, store, description and comments.

- Site: slickdeals.net
- Address: `reduck/slickdeals.net/get-product`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Give it the deal's link or its id from the other Slickdeals scripts. You get the price as posted, the store, the editor's notes, the description, the pictures and the link to the store. Comments come oldest first, 15 a page. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/slickdeals.net/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/slickdeals.net/get-product
```

## Input

- `deal` (string, required): The deal's id (deal_id of Search Slickdeals deals or Get Slickdeals frontpage deals) or its slickdeals.net/f/ link.
- `comments_page` (integer, optional): Page of comments, oldest first.

## Output

- `url` (string, required)
- `name` (string, required)
- `tags` (array, required): The deal's categories and tags, as listed under it.
- `price` (number | null, required): Null: the page shows no price for the product as a whole.
- `images` (array, required)
- `deal_id` (string, required)
- `comments` (array, required)
- `currency` (string, required): The currency of price, as a code: USD.
- `asin` (string | null, optional): The Amazon product of an Amazon deal, null otherwise.
- `brand` (string | null, optional)
- `views` (integer | null, optional)
- `votes` (integer | null, optional): Deal score.
- `author` (string | null, optional)
- `editor` (string | null, optional): The staff editor who wrote the notes, when there is one.
- `is_fire` (boolean, optional)
- `category` (string | null, optional)
- `link_url` (string | null, optional): The deal's link to the store, through Slickdeals' redirect.
- `store_id` (string | null, optional)
- `deal_type` (string | null, optional): As the site names it, for example frontpage, popular or expired.
- `posted_at` (string | null, optional)
- `is_expired` (boolean, optional)
- `price_text` (string | null, optional)
- `store_name` (string | null, optional)
- `description` (string | null, optional): The deal post's text.
- `editor_notes` (string | null, optional)
- `comment_count` (integer | null, optional)
- `comments_page` (integer, optional)
- `store_website` (string | null, optional): The store's site the deal leads to, for example amazon.com.
- `comments_pages` (integer, optional): How many pages of comments the deal has.
- `additional_info` (string | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Slickdeals deal" do?

Get one deal posted on Slickdeals, from its id or link, with one page of its comments: name, price and list price as posted, extra info such as shipping, store, brand, category, tags, whether it is expired or a fire deal, when it was posted and by whom, the editor's notes, the deal's description as text, its pictures, the link that leads to the store (through Slickdeals), the store's website and, for an Amazon deal, the product's ASIN, its score, views and comment count. Comments come oldest first, 15 a page, each with its author, date, text, reactions and reply count; pass comments_page for the next ones, up to comments_pages. A deal id that does not exist fails with an error that says so.

### How do I automatically get Slickdeals deal on slickdeals.net?

Ask an AI agent connected to Reduck to run reduck/slickdeals.net/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slickdeals.net/get-product

### Is there a slickdeals.net API to get Slickdeals deal?

You do not need one. "Get Slickdeals deal" drives the real slickdeals.net pages in a browser, so it works whether or not slickdeals.net offers an API for this.

### What information do I need to provide?

Required: deal. Optional: comments_page.

### What does it return?

It returns url, asin, name, tags, brand, price, views, votes, author, editor, images, deal_id, is_fire, category, comments, currency, link_url, store_id, deal_type, posted_at, is_expired, price_text, store_name, description, editor_notes, comment_count, comments_page, store_website, comments_pages, additional_info, list_price_text.

### Do I need to be logged in to slickdeals.net?

No. It only uses pages of slickdeals.net that are reachable without signing in.

### Does it change anything on slickdeals.net, or only read data?

It only reads. It looks things up on slickdeals.net and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/slickdeals.net/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/slickdeals.net/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/slickdeals.net/get-product
