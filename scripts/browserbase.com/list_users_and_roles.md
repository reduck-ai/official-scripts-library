# List Browserbase organization members and roles

Automatically list Browserbase organization members and roles on browserbase.com. Get the members of a Browserbase organization, with the email, role, project access and join date of each.

- Site: browserbase.com
- Address: `reduck/browserbase.com/list_users_and_roles`
- Updated: 2026-12-01 (v4)
- Author: Reduck AI (reduck)

## About

Use it to check who has access to your Browserbase organization. Give the organization slug, or leave it out to use the default one. It only reads, and changes nothing. It needs a browser signed in to Browserbase.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/browserbase.com/list_users_and_roles`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/browserbase.com/list_users_and_roles
```

## Input

- `org` (string, optional): Organization slug from browserbase.com/whoami. Omit for the default org.

## Output

- `org` (string, required)
- `count` (number, required)
- `members` (array, required)

## FAQ

### What does "List Browserbase organization members and roles" do?

Lists the members of a Browserbase organization with their email and the labels shown next to them: project access, role and join date. Pass org (the slug from browserbase.com/whoami) or omit it for the default org. Read-only. Fails with a sign-in error when the browser is not signed in to Browserbase.

### How do I automatically list Browserbase organization members and roles on browserbase.com?

Ask an AI agent connected to Reduck to run reduck/browserbase.com/list_users_and_roles, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/browserbase.com/list_users_and_roles

### Is there a browserbase.com API to list Browserbase organization members and roles?

You do not need one. "List Browserbase organization members and roles" drives the real browserbase.com pages in a browser, so it works whether or not browserbase.com offers an API for this.

### What information do I need to provide?

Optional: org.

### What does it return?

It returns org, count, members.

### Do I need to be logged in to browserbase.com?

Yes. It acts as you on browserbase.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for browserbase.com.

### Does it change anything on browserbase.com, or only read data?

It only reads. It looks things up on browserbase.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/browserbase.com/list_users_and_roles, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/browserbase.com/list_users_and_roles

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/browserbase.com/list_users_and_roles
