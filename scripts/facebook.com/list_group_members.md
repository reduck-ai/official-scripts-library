# Export a Facebook group member list

Automatically export a Facebook group member list on facebook.com. Export the member list of a Facebook group, with names, profile links and roles.

- Site: facebook.com
- Address: `reduck/facebook.com/list_group_members`
- Updated: 2026-12-01 (v9)
- Author: Reduck AI (reduck)

## About

Use it to see who is in a group and who to connect with. Each member gives the name, user id, profile link and the line Facebook shows, such as a role, a bio or when they joined. The order is Facebook's own: admins and contributors first, then recent members. You choose the maximum number of members. It needs a browser signed in to Facebook.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/facebook.com/list_group_members`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/facebook.com/list_group_members
```

## Input

- `groupId` (string, required): Numeric id or vanity slug from a group URL (the part after /groups/).
- `limit` (integer, optional): Max members to return. The member list loads as you scroll; the script keeps scrolling until it has this many or the list stops growing.

## FAQ

### What does "Export a Facebook group member list" do?

Export the member list of a Facebook group as structured data, the CSV-style export Facebook itself does not offer. List members of a Facebook group with name, userId, profileUrl, and a subtitle (a role like "Admin", a bio, mutual friends, or how long ago they joined, as Facebook shows it). Order follows Facebook's own members view (admins and group contributors, then recent members), so it doubles as a "who's active / who to connect with" surface. Results load as you scroll and are capped by limit.

### How do I automatically export a Facebook group member list on facebook.com?

Ask an AI agent connected to Reduck to run reduck/facebook.com/list_group_members, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/list_group_members

### Is there a facebook.com API to export a Facebook group member list?

You do not need one. "Export a Facebook group member list" drives the real facebook.com pages in a browser, so it works whether or not facebook.com offers an API for this.

### What information do I need to provide?

Required: groupId. Optional: limit.

### Do I need to be logged in to facebook.com?

Yes. It acts as you on facebook.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for facebook.com.

### Does it change anything on facebook.com, or only read data?

It only reads. It looks things up on facebook.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/facebook.com/list_group_members, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/list_group_members

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/facebook.com/list_group_members
