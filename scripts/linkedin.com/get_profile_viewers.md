# Get LinkedIn profile viewers

Automatically get LinkedIn profile viewers on linkedin.com. See who viewed your LinkedIn profile, with the total for the period and the details LinkedIn shows for each viewer.

- Site: linkedin.com
- Address: `reduck/linkedin.com/get_profile_viewers`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Use it to follow up with people who looked at your profile. For each viewer you get the name, headline, profile link and when they viewed, or a short teaser for a hidden viewer. A free account sees only a few viewers in detail, and the answer tells you when LinkedIn holds more. It needs a browser signed in to LinkedIn.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/linkedin.com/get_profile_viewers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/linkedin.com/get_profile_viewers
```

## Input

- `limit` (integer, optional): Most viewers to return.

## Output

- `total` (integer | null, required): Profile viewers in the period LinkedIn shows (past 90 days).
- `viewers` (array, required)
- `complete` (boolean, required): false when LinkedIn has more viewers than returned (limit reached, or a list only Premium can open).
- `shownCount` (integer, required)
- `privateModeCount` (integer | null, required): Viewers counted only in aggregate as private mode; null when LinkedIn does not show that count.

## FAQ

### What does "Get LinkedIn profile viewers" do?

List who viewed your LinkedIn profile: the total for the period LinkedIn shows, and each viewer it shows in detail (name, headline, profile link and when they viewed, or a teaser for a hidden viewer). A free account sees only a few viewers in detail; complete is false when LinkedIn holds more than returned.

### How do I automatically get LinkedIn profile viewers on linkedin.com?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/get_profile_viewers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/get_profile_viewers

### Is there a linkedin.com API to get LinkedIn profile viewers?

You do not need one. "Get LinkedIn profile viewers" drives the real linkedin.com pages in a browser, so it works whether or not linkedin.com offers an API for this.

### What information do I need to provide?

Optional: limit.

### What does it return?

It returns total, viewers, complete, shownCount, privateModeCount.

### Do I need to be logged in to linkedin.com?

Yes. It acts as you on linkedin.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for linkedin.com.

### Does it change anything on linkedin.com, or only read data?

It only reads. It looks things up on linkedin.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/get_profile_viewers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/get_profile_viewers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/linkedin.com/get_profile_viewers
