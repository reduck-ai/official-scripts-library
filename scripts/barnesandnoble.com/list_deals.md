# List Barnes & Noble deals

Automatically list Barnes & Noble deals on barnesandnoble.com. List the deals of Barnes & Noble (barnesandnoble.com, US): the products of one deals page, as its sections show them. Without tab, it reads Coupons & Deals (pages/coupons-deals), the shop's main deals page, with its offers on books, toys and music; books/50off is the 50% off books page and music/music-deals the music deals page. Each deal has its EAN, title, author or artist, format, URL, image, price and price before the discount (null when the card shows none), with the price text as shown, and the heading of its section, which names the offer (for example "30% Off Thousands of CDs"). A product can be in several sections. Also returns tabs: the deals pages the site's menu and footer link to, always with the page read. Pass a tab id back as tab to read that page. An unknown tab is refused. The deals pages change with the offers of the shop.

- Site: barnesandnoble.com
- Address: `reduck/barnesandnoble.com/list_deals`
- Updated: 2026-12-25 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barnesandnoble.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs of an earlier call (for example pages/coupons-deals, books/50off or music/music-deals). Omit for pages/coupons-deals.

## Output

- `tab` (string, required): The id of the deals page read.
- `url` (string, required): The deals page read.
- `tabs` (array, required): The deals pages the site's menu links to, with the page read. Pass an id back as tab.
- `deals` (array, required): The products of the page's sections, in page order.
- `title` (string | null, optional): The heading of the deals page.

## FAQ

### What does "List Barnes & Noble deals" do?

List the deals of Barnes & Noble (barnesandnoble.com, US): the products of one deals page, as its sections show them. Without tab, it reads Coupons & Deals (pages/coupons-deals), the shop's main deals page, with its offers on books, toys and music; books/50off is the 50% off books page and music/music-deals the music deals page. Each deal has its EAN, title, author or artist, format, URL, image, price and price before the discount (null when the card shows none), with the price text as shown, and the heading of its section, which names the offer (for example "30% Off Thousands of CDs"). A product can be in several sections. Also returns tabs: the deals pages the site's menu and footer link to, always with the page read. Pass a tab id back as tab to read that page. An unknown tab is refused. The deals pages change with the offers of the shop.

### How do I automatically list Barnes & Noble deals on barnesandnoble.com?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/list_deals

### Is there a barnesandnoble.com API to list Barnes & Noble deals?

You do not need one. "List Barnes & Noble deals" drives the real barnesandnoble.com pages in a browser, so it works whether or not barnesandnoble.com offers an API for this.

### What information do I need to provide?

Optional: tab.

### What does it return?

It returns tab, url, tabs, deals, title.

### Do I need to be logged in to barnesandnoble.com?

No. It only uses pages of barnesandnoble.com that are reachable without signing in.

### Does it change anything on barnesandnoble.com, or only read data?

It only reads. It looks things up on barnesandnoble.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barnesandnoble.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barnesandnoble.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barnesandnoble.com/list_deals
