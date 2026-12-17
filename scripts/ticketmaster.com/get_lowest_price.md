# Get Ticketmaster event lowest ticket price

Automatically get Ticketmaster event lowest ticket price on ticketmaster.com. Get the lowest listed ticket price and its currency for a Ticketmaster event.

- Site: ticketmaster.com
- Address: `reduck/ticketmaster.com/get_lowest_price`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to follow ticket prices for an event. It reads the event page with Ticketmaster's own lowest-price-first order. It fails when the event shows no ticket list, for example when it is cancelled, sold out or off sale. It needs a browser signed in to Ticketmaster.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ticketmaster.com/get_lowest_price`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ticketmaster.com/get_lowest_price
```

## Input

- `url` (string, required): The event's Ticketmaster URL, from search_events.

## Output

- `url` (string, required)
- `currency` (string, required)
- `lowestPrice` (number, required)

## FAQ

### What does "Get Ticketmaster event lowest ticket price" do?

Open a Ticketmaster event page and return the lowest listed ticket price (Ticketmaster's own default "lowest price first" ticket list ordering) plus currency. Fails with a signed-out error when the browser is not signed in to Ticketmaster, and with an error when the event shows no ticket list (cancelled, sold out or off sale).

### How do I automatically get Ticketmaster event lowest ticket price on ticketmaster.com?

Ask an AI agent connected to Reduck to run reduck/ticketmaster.com/get_lowest_price, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ticketmaster.com/get_lowest_price

### Is there a ticketmaster.com API to get Ticketmaster event lowest ticket price?

You do not need one. "Get Ticketmaster event lowest ticket price" drives the real ticketmaster.com pages in a browser, so it works whether or not ticketmaster.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, currency, lowestPrice.

### Do I need to be logged in to ticketmaster.com?

Yes. It acts as you on ticketmaster.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for ticketmaster.com.

### Does it change anything on ticketmaster.com, or only read data?

It only reads. It looks things up on ticketmaster.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ticketmaster.com/get_lowest_price, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ticketmaster.com/get_lowest_price

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ticketmaster.com/get_lowest_price
