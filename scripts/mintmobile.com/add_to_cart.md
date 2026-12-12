# Add a Mint Mobile device to the cart

Automatically add a Mint Mobile device to the cart on mintmobile.com. Put one device sold on mintmobile.com in the cart of this browser, no sign-in needed: the device by its URL (as get-product, search-products or list_deals return it), its colour and storage, the Mint plan bundled with it (Mint sells a phone with a plan) and the SIM type; options left out keep the page's default. Adds one unit per call. Returns what was added and the cart as the site holds it after the add: each line with its sku, name, price, price before a reduction, quantity and whether it is the device or its plan, and the subtotal. Orders nothing. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the site stops serving its pages' scripts to other browsers after a few loads.

- Site: mintmobile.com
- Address: `reduck/mintmobile.com/add_to_cart`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mintmobile.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/add_to_cart
```

## Input

- `url` (string, required): The device page, e.g. https://www.mintmobile.com/devices/motorola-moto-g-play-2026/14185270.
- `plan` (string, optional): The Mint plan to bundle, by its SKU, e.g. MINT-SMALL-12 (12 months, 6GB) or MINT-UNLIMITED-12. Omit for the page's default plan.
- `color` (string, optional): A colour of the device as get-product names it in variants options (e.g. Gray). Omit for the page's default.
- `storage` (string, optional): A storage of the device as get-product names it (e.g. 256GB). Omit for the page's default.
- `sim_type` (string, optional): eSIM or physical SIM. Omit for the page's default.

## Output

- `added` (object, required)
- `items` (array, required)
- `subtotal` (number | null, required)
- `count` (integer | null, optional)
- `currency` (string, optional)

## FAQ

### What does "Add a Mint Mobile device to the cart" do?

Put one device sold on mintmobile.com in the cart of this browser, no sign-in needed: the device by its URL (as get-product, search-products or list_deals return it), its colour and storage, the Mint plan bundled with it (Mint sells a phone with a plan) and the SIM type; options left out keep the page's default. Adds one unit per call. Returns what was added and the cart as the site holds it after the add: each line with its sku, name, price, price before a reduction, quantity and whether it is the device or its plan, and the subtotal. Orders nothing. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the site stops serving its pages' scripts to other browsers after a few loads.

### How do I automatically add a Mint Mobile device to the cart on mintmobile.com?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/add_to_cart

### Is there a mintmobile.com API to add a Mint Mobile device to the cart?

You do not need one. "Add a Mint Mobile device to the cart" drives the real mintmobile.com pages in a browser, so it works whether or not mintmobile.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: plan, color, storage, sim_type.

### What does it return?

It returns added, count, items, currency, subtotal.

### Do I need to be logged in to mintmobile.com?

No. It only uses pages of mintmobile.com that are reachable without signing in.

### Does it change anything on mintmobile.com, or only read data?

It makes changes on mintmobile.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mintmobile.com/add_to_cart
