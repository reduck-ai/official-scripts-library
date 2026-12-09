# Add Audio-Technica product to bag

Automatically add Audio-Technica product to bag on audio-technica.com. Put one product of the Audio-Technica US store (audio-technica.com/en-us) in the shopping bag of a browser that is not signed in, in the color you choose and the quantity you choose. Takes the product page URL or its URL key (for example ath-m50x). Returns the bag line of the product after the add (name, quantity, line total), the number of items in the bag and the subtotal. When the product is already in the bag, the quantity adds to it; the bag holds at most 9 of one item. A product the store does not sell online (no Add to Bag button) or an unknown color is refused.

- Site: audio-technica.com
- Address: `reduck/audio-technica.com/add_to_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audio-technica.com/add_to_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/add_to_cart
```

## Input

- `url` (string, required): The product page URL on audio-technica.com/en-us, or its URL key (for example ath-m50x).
- `color` (string, optional): The color to add, as the product page names it (for example Black or White). Case does not matter. Omit it to add the color the page selects first.
- `quantity` (integer, optional): How many to add.

## Output

- `url` (string, required): The product page URL.
- `line` (object, required): The bag line of the product after the add.
- `color` (string | null, optional): The color added, as the product page names it; null for a product with no color option.
- `cart_url` (string, optional): The URL of the bag page.
- `subtotal` (string | null, optional): The subtotal text of the bag, for example "2 items | $497.00".
- `cart_count` (integer | null, optional): The number of units in the bag, as its icon shows it.

## FAQ

### What does "Add Audio-Technica product to bag" do?

Put one product of the Audio-Technica US store (audio-technica.com/en-us) in the shopping bag of a browser that is not signed in, in the color you choose and the quantity you choose. Takes the product page URL or its URL key (for example ath-m50x). Returns the bag line of the product after the add (name, quantity, line total), the number of items in the bag and the subtotal. When the product is already in the bag, the quantity adds to it; the bag holds at most 9 of one item. A product the store does not sell online (no Add to Bag button) or an unknown color is refused.

### How do I automatically add Audio-Technica product to bag on audio-technica.com?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/add_to_cart

### Is there a audio-technica.com API to add Audio-Technica product to bag?

You do not need one. "Add Audio-Technica product to bag" drives the real audio-technica.com pages in a browser, so it works whether or not audio-technica.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: color, quantity.

### What does it return?

It returns url, line, color, cart_url, subtotal, cart_count.

### Do I need to be logged in to audio-technica.com?

No. It only uses pages of audio-technica.com that are reachable without signing in.

### Does it change anything on audio-technica.com, or only read data?

It makes changes on audio-technica.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/add_to_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/add_to_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audio-technica.com/add_to_cart
