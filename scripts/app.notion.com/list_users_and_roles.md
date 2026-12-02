# List Notion workspace members and guests

Automatically list Notion workspace members and guests on app.notion.com. Get the email addresses of the members and guests of your Notion workspace, with the seat counts.

- Site: app.notion.com
- Address: `reduck/app.notion.com/list_users_and_roles`
- Updated: 2026-12-01 (v9)
- Author: Reduck AI (reduck)

## About

Use it to audit who has access to a workspace. It returns the full list and changes nothing. It reads the workspace that is active in the browser. It needs a browser signed in to Notion as a workspace owner.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.notion.com/list_users_and_roles`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.notion.com/list_users_and_roles
```

## Input

It takes no input.

## Output

- `guestEmails` (array, required): Emails on the Guests tab, as Notion lists them
- `memberEmails` (array, required): Emails on the Members tab, as Notion lists them
- `guestCount` (number | null, optional): Guest count as the workspace itself reports it
- `memberCount` (number | null, optional): Member count as the workspace itself reports it

## FAQ

### What does "List Notion workspace members and guests" do?

List the email addresses of a Notion workspace's members and guests, along with the seat counters. Read-only: it changes nothing. The full member list is returned, including the rows Notion only loads as you scroll. Acts on the workspace currently active in the browser, so there is no workspace name to pass. Requires being signed into Notion as a workspace owner.

### How do I automatically list Notion workspace members and guests on app.notion.com?

Ask an AI agent connected to Reduck to run reduck/app.notion.com/list_users_and_roles, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.notion.com/list_users_and_roles

### Is there a app.notion.com API to list Notion workspace members and guests?

You do not need one. "List Notion workspace members and guests" drives the real app.notion.com pages in a browser, so it works whether or not app.notion.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns guestCount, guestEmails, memberCount, memberEmails.

### Do I need to be logged in to app.notion.com?

Yes. It acts as you on app.notion.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for app.notion.com.

### Does it change anything on app.notion.com, or only read data?

It only reads. It looks things up on app.notion.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.notion.com/list_users_and_roles, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.notion.com/list_users_and_roles

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.notion.com/list_users_and_roles
