# List GitHub org members and roles

Automatically list GitHub org members and roles on github.com. Get the members of a GitHub organization, with their role, plus the pending invitations.

- Site: github.com
- Address: `reduck/github.com/list_users_and_roles`
- Updated: 2026-12-01 (v13)
- Author: Reduck AI (reduck)

## About

Use it to review who has access to an organization. You get each member's login, profile link and role when your account can see it, 30 members per page. Only organization owners can see pending invitations; for other accounts the list is empty with a note. It needs a browser signed in to GitHub.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/github.com/list_users_and_roles`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/github.com/list_users_and_roles
```

## Input

- `org` (string, required): GitHub organization login, e.g. "acme" (from github.com/orgs/<org>/people).
- `page` (integer, optional): Page of the members list, 1-indexed (GitHub shows 30 people per page). Use hasNextPage to know whether to ask for the next one.

## Output

- `org` (string, required)
- `page` (integer, required)
- `members` (array, required)
- `hasNextPage` (boolean, required)
- `pendingInvitations` (array, required)
- `totalPages` (integer | null, optional)
- `membersNote` (string, optional)
- `pendingInvitationsNote` (string, optional)

## FAQ

### What does "List GitHub org members and roles" do?

List a GitHub organization's members (login, profile URL, and org role when the account can see it), one page of 30 at a time, with hasNextPage and totalPages for paging, plus pending invitations (email, role), which only org owners can see; otherwise the list is empty with a note saying why. Requires org (the org login). Fails with a sign-in error when the browser is not signed in to GitHub.

### How do I automatically list GitHub org members and roles on github.com?

Ask an AI agent connected to Reduck to run reduck/github.com/list_users_and_roles, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/github.com/list_users_and_roles

### Is there a github.com API to list GitHub org members and roles?

You do not need one. "List GitHub org members and roles" drives the real github.com pages in a browser, so it works whether or not github.com offers an API for this.

### What information do I need to provide?

Required: org. Optional: page.

### What does it return?

It returns org, page, members, totalPages, hasNextPage, membersNote, pendingInvitations, pendingInvitationsNote.

### Do I need to be logged in to github.com?

Yes. It acts as you on github.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for github.com.

### Does it change anything on github.com, or only read data?

It only reads. It looks things up on github.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/github.com/list_users_and_roles, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/github.com/list_users_and_roles

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/github.com/list_users_and_roles
