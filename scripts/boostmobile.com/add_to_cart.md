# Add a Boost Mobile phone to the cart

Automatically add a Boost Mobile phone to the cart on boostmobile.com. Put one phone of Boost Mobile's shop in the cart of this browser (no sign-in), as one new line with a new number: its options (for example Color and Storage), its plan, an optional deal and the device protection choice, as the product page offers them. Each call adds one line with one phone; the shop has no quantity for devices. Options, plans and deals are named as get-product returns them; a name the page does not offer fails with an error that lists the ones it does. A deal can limit the plans the page allows. Watches and tablets, whose page asks how to pay first, are not supported yet and fail with an error that says so. Returns the line added and the cart's item count.

- Site: boostmobile.com
- Address: `reduck/boostmobile.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boostmobile.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/add_to_cart
```

## Input

- `id` (string, optional): The name of the product in its URL, for example iphone-17. Give url or id.
- `url` (string, optional): The product page, for example https://www.boostmobile.com/shop/iphone-17.html. Give url or id.
- `deal` (string, optional): The id of a deal of get-product's deals, for example 002564-NONPORT003. Omitted, the device at its full price.
- `plan` (string, optional): The plan's name as the page shows it, for example Unlimited or Unlimited Premium. Omitted, the page's selected plan.
- `options` (object, optional): Option name to value, as get-product's options name them, for example {"Color": "Lavender", "Storage": "256 GB"}. An option left out keeps the page's selection.
- `protection` (boolean, optional): true adds the page's device protection plan (Boost Protect), false declines it.

## Output

- `added` (object, required)
- `cart_url` (string, required)
- `cart_count` (integer | null, required): The count the cart icon shows.

## FAQ

### What does "Add a Boost Mobile phone to the cart" do?

Put one phone of Boost Mobile's shop in the cart of this browser (no sign-in), as one new line with a new number: its options (for example Color and Storage), its plan, an optional deal and the device protection choice, as the product page offers them. Each call adds one line with one phone; the shop has no quantity for devices. Options, plans and deals are named as get-product returns them; a name the page does not offer fails with an error that lists the ones it does. A deal can limit the plans the page allows. Watches and tablets, whose page asks how to pay first, are not supported yet and fail with an error that says so. Returns the line added and the cart's item count.

### How do I automatically add a Boost Mobile phone to the cart on boostmobile.com?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/add_to_cart

### Is there a boostmobile.com API to add a Boost Mobile phone to the cart?

You do not need one. "Add a Boost Mobile phone to the cart" drives the real boostmobile.com pages in a browser, so it works whether or not boostmobile.com offers an API for this.

### What information do I need to provide?

Optional: id, url, deal, plan, options, protection.

### What does it return?

It returns added, cart_url, cart_count.

### Do I need to be logged in to boostmobile.com?

No. It only uses pages of boostmobile.com that are reachable without signing in.

### Does it change anything on boostmobile.com, or only read data?

It makes changes on boostmobile.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boostmobile.com/add_to_cart
