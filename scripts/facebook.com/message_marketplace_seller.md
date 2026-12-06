# Message a Facebook Marketplace seller

Write a message to the seller of a Facebook Marketplace listing, and send it if you ask.

- Site: facebook.com
- Address: `reduck/facebook.com/message_marketplace_seller`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

Use it to ask a seller if an item is still available, or to make an offer. By default it types the message and does not send it, so you can check the text first. Set send to true to send the message as you. A listing you cannot message, such as your own or a removed one, gives an error. It needs a browser signed in to Facebook.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/facebook.com/message_marketplace_seller`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/facebook.com/message_marketplace_seller
```

## Input

- `listing` (string, required): Listing id or item link, from search_marketplace_listings.
- `message` (string, required)
- `send` (boolean, optional): false types the message without sending it.

## Output

- `sent` (boolean, required)
- `listingId` (string, required)
- `sellerName` (string | null, required)
- `typedMessage` (string | null, required)

## FAQ

### What does "Message a Facebook Marketplace seller" do?

Open a Facebook Marketplace listing's message box as the signed-in account and type a message to its seller. With send false (the default) the message is typed and left unsent, and the script returns what the box holds; with send true it is sent. A listing you cannot message (your own, removed, or messaging off) returns an error.

### What information do I need to provide?

Required: listing, message. Optional: send.

### What does it return?

It returns sent, listingId, sellerName, typedMessage.

### Do I need to be logged in to facebook.com?

Yes. It acts as you on facebook.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for facebook.com.

### Does it change anything on facebook.com, or only read data?

It makes changes on facebook.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/facebook.com/message_marketplace_seller, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/message_marketplace_seller

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/facebook.com/message_marketplace_seller
