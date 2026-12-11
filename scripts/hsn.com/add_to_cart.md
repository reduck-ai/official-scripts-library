# Add to HSN bag

Automatically add to HSN bag on hsn.com. Add an HSN product to this browser's guest bag, from its product id or URL, in the variant (color, size) given by its variant_id and a quantity from 1 to 10, as the product page's Add To Bag button does (no protection plan). Returns what HSN added: product, variant, SKU, title, brand, quantity, price in USD, the bag line id, and the number of items in the bag afterwards. A product with options needs variant_id (Get HSN product lists the variants); an unknown product, an unknown variant, or a quantity above what HSN allows fails with an error that says so, and nothing is added. Run it on a managed browser in the US (browser "cloud", country "US"): HSN refuses adds from other browsers. Nothing is ordered.

- Site: hsn.com
- Address: `reduck/hsn.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hsn.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hsn.com/add_to_cart
```

## Input

- `product` (string, required): The HSN product id (the number at the end of its URL, as hsn.com/search-products and hsn.com/get-product return it), or the product's URL https://www.hsn.com/products/<name>/<id>.
- `quantity` (integer, optional): How many to add, 1 to 10. HSN may allow fewer for a product.
- `variant_id` (string, optional): The variant to add, the web_id of one of the variants hsn.com/get-product returns for the product. Required when the product has variants (options such as color or size); leave it out for a product with none.

## Output

- `added` (boolean, required): True when HSN confirmed the add.
- `quantity` (integer, required)
- `product_id` (string, required)
- `variant_id` (string, required): The variant added: its web id, the product id for a product with no options.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `price` (object | null, optional): The unit price HSN gave for the item added.
- `title` (string | null, optional)
- `bag_url` (string, optional)
- `waitlist` (boolean, optional): True when HSN put the item on its waitlist instead of selling it now.
- `list_price` (object | null, optional): The original unit price HSN gave, when above the price. Null otherwise.
- `bag_item_id` (string | null, optional): HSN's id of the bag line it created.
- `option_codes` (array, optional): HSN's codes of the options chosen, as get-product lists them. Empty for a product with no options.
- `bag_item_count` (integer | null, optional): The number of items the bag holds after the add, as the page's header counts them.

## FAQ

### What does "Add to HSN bag" do?

Add an HSN product to this browser's guest bag, from its product id or URL, in the variant (color, size) given by its variant_id and a quantity from 1 to 10, as the product page's Add To Bag button does (no protection plan). Returns what HSN added: product, variant, SKU, title, brand, quantity, price in USD, the bag line id, and the number of items in the bag afterwards. A product with options needs variant_id (Get HSN product lists the variants); an unknown product, an unknown variant, or a quantity above what HSN allows fails with an error that says so, and nothing is added. Run it on a managed browser in the US (browser "cloud", country "US"): HSN refuses adds from other browsers. Nothing is ordered.

### How do I automatically add to HSN bag on hsn.com?

Ask an AI agent connected to Reduck to run reduck/hsn.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/add_to_cart

### Is there a hsn.com API to add to HSN bag?

You do not need one. "Add to HSN bag" drives the real hsn.com pages in a browser, so it works whether or not hsn.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: quantity, variant_id.

### What does it return?

It returns sku, added, brand, price, title, bag_url, quantity, waitlist, list_price, product_id, variant_id, bag_item_id, option_codes, bag_item_count.

### Do I need to be logged in to hsn.com?

No. It only uses pages of hsn.com that are reachable without signing in.

### Does it change anything on hsn.com, or only read data?

It makes changes on hsn.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hsn.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hsn.com/add_to_cart
