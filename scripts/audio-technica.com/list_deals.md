# List Audio-Technica US deals

Automatically list Audio-Technica US deals on audio-technica.com. List the products on the sale page of the Audio-Technica US store (audio-technica.com/en-us/sale): each product's model name, description, URL, image, price, price before discount (struck through), deal label, colors, and the sale and section it is listed in. Also returns the sections the page shows today (for example Clearance: Clearance Microphones) with their sale period. Pass a section id from tabs as tab to read that section only. Sales that are over or not started are not shown on the page and are not returned; when the page shows no sale, tabs and deals are empty. Certified refurbished products are on the separate outlet store, not here.

- Site: audio-technica.com
- Address: `reduck/audio-technica.com/list_deals`
- Updated: 2026-12-08 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/audio-technica.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/list_deals
```

## Input

- `tab` (string, optional): A section of the sale page, by its id from tabs of an earlier call (for example clearance/clearance-microphones). Omit to read every section the page shows.

## Output

- `tab` (string | null, required): The tab asked for, or null for every section.
- `url` (string, required): The sale page that was read.
- `tabs` (array, required): The sections the sale page shows today, in page order. Pass an id back as tab.
- `deals` (array, required): The products of the sections read, in page order.

## FAQ

### What does "List Audio-Technica US deals" do?

List the products on the sale page of the Audio-Technica US store (audio-technica.com/en-us/sale): each product's model name, description, URL, image, price, price before discount (struck through), deal label, colors, and the sale and section it is listed in. Also returns the sections the page shows today (for example Clearance: Clearance Microphones) with their sale period. Pass a section id from tabs as tab to read that section only. Sales that are over or not started are not shown on the page and are not returned; when the page shows no sale, tabs and deals are empty. Certified refurbished products are on the separate outlet store, not here.

### How do I automatically list Audio-Technica US deals on audio-technica.com?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/list_deals

### Is there a audio-technica.com API to list Audio-Technica US deals?

You do not need one. "List Audio-Technica US deals" drives the real audio-technica.com pages in a browser, so it works whether or not audio-technica.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals.

### Do I need to be logged in to audio-technica.com?

No. It only uses pages of audio-technica.com that are reachable without signing in.

### Does it change anything on audio-technica.com, or only read data?

It only reads. It looks things up on audio-technica.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/audio-technica.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/audio-technica.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/audio-technica.com/list_deals
