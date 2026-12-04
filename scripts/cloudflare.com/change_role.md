# Cloudflare: change member role

Automatically change member role on cloudflare.com. Change the role of one member in a Cloudflare account, and get the previous and the new role.

- Site: cloudflare.com
- Address: `reduck/cloudflare.com/change_role`
- Updated: 2026-11-30 (v12)
- Author: Reduck AI (reduck)

## About

Give it the member's email and the name of the new role as Cloudflare shows it. It makes the change as you. It fails if the member has more than one permission policy on the account. It needs a browser signed in to Cloudflare.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cloudflare.com/change_role`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/change_role
```

## Input

- `role` (string, required): Exact new role name as shown in the account's permission-policy role picker, e.g. "Administrator", "Billing".
- `email` (string, required): Email address of the member to change.
- `accountId` (string, required): Cloudflare account id the member belongs to.

## Output

- `email` (string, required)
- `newRole` (string, required)
- `accountId` (string, required)
- `previousRoles` (array, required)

## FAQ

### What does "Cloudflare: change member role" do?

Change one member's role within one Cloudflare account, by the member's email and the new role's name as shown in Cloudflare. Returns the previous and new roles. Fails if the member has more than one permission policy on the account, since the change would be ambiguous.

### How do I automatically change member role on cloudflare.com?

Ask an AI agent connected to Reduck to run reduck/cloudflare.com/change_role, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/change_role

### Is there a cloudflare.com API to change member role?

You do not need one. "Cloudflare: change member role" drives the real cloudflare.com pages in a browser, so it works whether or not cloudflare.com offers an API for this.

### What information do I need to provide?

Required: accountId, email, role.

### What does it return?

It returns email, newRole, accountId, previousRoles.

### Do I need to be logged in to cloudflare.com?

Yes. It acts as you on cloudflare.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for cloudflare.com.

### Does it change anything on cloudflare.com, or only read data?

It makes changes on cloudflare.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cloudflare.com/change_role, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/change_role

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cloudflare.com/change_role
