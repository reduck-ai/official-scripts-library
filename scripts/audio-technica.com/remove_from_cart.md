# Remove Audio-Technica bag item

Automatically remove Audio-Technica bag item on audio-technica.com. Remove one line from the shopping bag of the Audio-Technica US store (audio-technica.com/en-us) for a browser that is not signed in. Takes the line id that List Audio-Technica bag items and Add Audio-Technica product to bag return. Returns the removed line's name and the lines left in the bag with the unit count. A line id that is not in the bag is refused. Run it in the browser that holds the bag: a new browser has an empty bag.

- Site: audio-technica.com
- Address: `reduck/audio-technica.com/remove_from_cart`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audio-technica.com/remove_from_cart`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/remove_from_cart
```

## Input

- `item_id` (string, required): The id of the bag line to remove, as list_cart_items and add_to_cart return it (for example 132994).

## Output

- `items` (array, required): The lines left in the bag.
- `removed` (object, required): The line that was removed.
- `cart_count` (integer, required): The number of units left in the bag, as its icon shows it.

## FAQ

### What does "Remove Audio-Technica bag item" do?

Remove one line from the shopping bag of the Audio-Technica US store (audio-technica.com/en-us) for a browser that is not signed in. Takes the line id that List Audio-Technica bag items and Add Audio-Technica product to bag return. Returns the removed line's name and the lines left in the bag with the unit count. A line id that is not in the bag is refused. Run it in the browser that holds the bag: a new browser has an empty bag.

### How do I automatically remove Audio-Technica bag item on audio-technica.com?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/remove_from_cart

### Is there a audio-technica.com API to remove Audio-Technica bag item?

You do not need one. "Remove Audio-Technica bag item" drives the real audio-technica.com pages in a browser, so it works whether or not audio-technica.com offers an API for this.

### What information do I need to provide?

Required: item_id.

### What does it return?

It returns items, removed, cart_count.

### Do I need to be logged in to audio-technica.com?

No. It only uses pages of audio-technica.com that are reachable without signing in.

### Does it change anything on audio-technica.com, or only read data?

It makes changes on audio-technica.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/remove_from_cart, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/remove_from_cart

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audio-technica.com/remove_from_cart
