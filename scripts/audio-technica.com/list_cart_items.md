# List Audio-Technica bag items

Automatically list Audio-Technica bag items on audio-technica.com. List the items in the shopping bag of the Audio-Technica US store (audio-technica.com/en-us) for a browser that is not signed in: each line's name (model and color), product page URL, picture, quantity and line total in USD, plus the number of units in the bag and the subtotal. An empty bag returns an empty items list. Run it in the browser that put the items in the bag (Add Audio-Technica product to bag): a new browser has an empty bag.

- Site: audio-technica.com
- Address: `reduck/audio-technica.com/list_cart_items`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audio-technica.com/list_cart_items`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/list_cart_items
```

## Input

It takes no input.

## Output

- `items` (array, required): The lines of the bag, in the order the bag shows them.
- `cart_url` (string, required): The URL of the bag page.
- `cart_count` (integer, required): The number of units in the bag, as its icon shows it.
- `currency` (string, optional): The currency of the prices (USD).
- `subtotal` (string | null, optional): The subtotal text of the bag, for example "1 item | $159.00"; null for an empty bag.

## FAQ

### What does "List Audio-Technica bag items" do?

List the items in the shopping bag of the Audio-Technica US store (audio-technica.com/en-us) for a browser that is not signed in: each line's name (model and color), product page URL, picture, quantity and line total in USD, plus the number of units in the bag and the subtotal. An empty bag returns an empty items list. Run it in the browser that put the items in the bag (Add Audio-Technica product to bag): a new browser has an empty bag.

### How do I automatically list Audio-Technica bag items on audio-technica.com?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/list_cart_items

### Is there a audio-technica.com API to list Audio-Technica bag items?

You do not need one. "List Audio-Technica bag items" drives the real audio-technica.com pages in a browser, so it works whether or not audio-technica.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns items, cart_url, currency, subtotal, cart_count.

### Do I need to be logged in to audio-technica.com?

No. It only uses pages of audio-technica.com that are reachable without signing in.

### Does it change anything on audio-technica.com, or only read data?

It only reads. It looks things up on audio-technica.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/list_cart_items, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/list_cart_items

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audio-technica.com/list_cart_items
