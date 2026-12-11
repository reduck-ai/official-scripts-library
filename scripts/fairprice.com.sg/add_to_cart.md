# Add to FairPrice cart

Automatically add to FairPrice cart on fairprice.com.sg. Puts a quantity of one FairPrice product in the cart of a browser that is not signed in, and returns the cart line and the cart totals. The first add of a browser asks for a delivery location: give a Singapore postal code.

- Site: fairprice.com.sg
- Address: `reduck/fairprice.com.sg/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fairprice.com.sg/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/add_to_cart
```

## Input

- `quantity` (integer, required): How many items to add to what the cart already holds.
- `url` (string, optional): Link of a product page, e.g. https://www.fairprice.com.sg/product/milo-chocolate-malt-milk-uht-packet-drink-24-x-200ml-ctn-12700043.
- `product_id` (string, optional): The item number of the product (the number at the end of its link), e.g. 12700043. Used when url is not given.
- `postal_code` (string, optional): Singapore postal code of the delivery address, e.g. 018956. The site asks for it on the first add of a browser that has no delivery location.

## Output

- `cart` (object, required)
- `line` (object, required)
- `previous_quantity` (integer, required): Quantity of this product in the cart before the add.

## FAQ

### What does "Add to FairPrice cart" do?

Puts a quantity of one FairPrice product in the cart of a browser that is not signed in, and returns the cart line and the cart totals. The first add of a browser asks for a delivery location: give a Singapore postal code.

### How do I automatically add to FairPrice cart on fairprice.com.sg?

Ask an AI agent connected to Reduck to run reduck/fairprice.com.sg/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/add_to_cart

### Is there a fairprice.com.sg API to add to FairPrice cart?

You do not need one. "Add to FairPrice cart" drives the real fairprice.com.sg pages in a browser, so it works whether or not fairprice.com.sg offers an API for this.

### What information do I need to provide?

Required: quantity. Optional: url, product_id, postal_code.

### What does it return?

It returns cart, line, previous_quantity.

### Do I need to be logged in to fairprice.com.sg?

No. It only uses pages of fairprice.com.sg that are reachable without signing in.

### Does it change anything on fairprice.com.sg, or only read data?

It makes changes on fairprice.com.sg, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fairprice.com.sg/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fairprice.com.sg/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fairprice.com.sg/add_to_cart
