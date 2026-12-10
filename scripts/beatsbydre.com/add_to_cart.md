# Add a product to the Beats by Dre US bag

Automatically add a product to the Beats by Dre US bag on beatsbydre.com. Add a Beats by Dre US (www.beatsbydre.com) product to the bag of this browser, in one color, with a quantity from 1 to 6, as the product page's Add to bag button does (one unit per press). Give the product page URL (as Search and Get Beats by Dre product return it) and, for another color, its SKU (e.g. MUW43LL/A or MUW43). Returns the line added with its SKU, name, color, unit price in US dollars, the units added and now in the bag, and the bag's line count and unit count. Works as a guest: the bag lives in this browser, so lines already in it stay, and on a browser that does not keep the site's storage between runs it does not persist. The site caps the units of one product per order and the lines of a bag: when an add reaches a cap, the run fails with a user error that says how many units were added. A color that is not on the page, or a product the page does not offer to buy, fails with an error and nothing is added. Nothing is paid or ordered.

- Site: beatsbydre.com
- Address: `reduck/beatsbydre.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beatsbydre.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/add_to_cart
```

## Input

- `url` (string, required): Product page on www.beatsbydre.com, e.g. https://www.beatsbydre.com/headphones/solo4-wireless (from Search or Get Beats by Dre product). A ?sku= in it picks the color.
- `sku` (string, optional): The SKU of the color to add, e.g. MUW43LL/A or MUW43 (Get Beats by Dre product gives it). Omit for the color the URL shows.
- `quantity` (integer, optional): Units to add.

## Output

- `sku` (string, required)
- `added` (integer, required)
- `quantity_in_cart` (integer, required)
- `url` (string, optional)
- `name` (string | null, optional)
- `color` (string | null, optional)
- `items` (array, optional): Every line of the bag after the add, as the site stores it.
- `currency` (string, optional)
- `cart_lines` (integer, optional)
- `cart_units` (integer, optional)
- `price_text` (string | null, optional)
- `unit_price` (number | null, optional): In USD, as the product page gives it.
- `product_key` (string | null, optional): The site's id of the product family; the per-product cap counts all its colors.

## FAQ

### What does "Add a product to the Beats by Dre US bag" do?

Add a Beats by Dre US (www.beatsbydre.com) product to the bag of this browser, in one color, with a quantity from 1 to 6, as the product page's Add to bag button does (one unit per press). Give the product page URL (as Search and Get Beats by Dre product return it) and, for another color, its SKU (e.g. MUW43LL/A or MUW43). Returns the line added with its SKU, name, color, unit price in US dollars, the units added and now in the bag, and the bag's line count and unit count. Works as a guest: the bag lives in this browser, so lines already in it stay, and on a browser that does not keep the site's storage between runs it does not persist. The site caps the units of one product per order and the lines of a bag: when an add reaches a cap, the run fails with a user error that says how many units were added. A color that is not on the page, or a product the page does not offer to buy, fails with an error and nothing is added. Nothing is paid or ordered.

### How do I automatically add a product to the Beats by Dre US bag on beatsbydre.com?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/add_to_cart

### Is there a beatsbydre.com API to add a product to the Beats by Dre US bag?

You do not need one. "Add a product to the Beats by Dre US bag" drives the real beatsbydre.com pages in a browser, so it works whether or not beatsbydre.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: sku, quantity.

### What does it return?

It returns sku, url, name, added, color, items, currency, cart_lines, cart_units, price_text, unit_price, product_key, quantity_in_cart.

### Do I need to be logged in to beatsbydre.com?

No. It only uses pages of beatsbydre.com that are reachable without signing in.

### Does it change anything on beatsbydre.com, or only read data?

It makes changes on beatsbydre.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beatsbydre.com/add_to_cart
