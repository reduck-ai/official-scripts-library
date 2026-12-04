# Cloudflare: remove member

Automatically remove member on cloudflare.com. Remove a member from a Cloudflare account by email.

- Site: cloudflare.com
- Address: `reduck/cloudflare.com/delete_user`
- Updated: 2026-11-30 (v13)
- Author: Reduck AI (reduck)

## About

Use it to take away a person's access, for example when they leave the team. It fails with a clear message when the email is not a member, is your own account, or the account is not reachable. It removes the member as you. It needs a browser signed in to Cloudflare.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cloudflare.com/delete_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/delete_user
```

## Input

- `email` (string, required): Email address of the member to remove.
- `accountId` (string, required): Cloudflare account id to remove the member from.

## Output

- `email` (string, required)
- `status` (string, required)
- `accountId` (string, required)

## FAQ

### What does "Cloudflare: remove member" do?

Remove a member from one Cloudflare account by email (any letter case). Returns the removed email, accountId and status. Fails with a clear message when the email is not a member, is the signed-in user, or the account is not reachable.

### How do I automatically remove member on cloudflare.com?

Ask an AI agent connected to Reduck to run reduck/cloudflare.com/delete_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/delete_user

### Is there a cloudflare.com API to remove member?

You do not need one. "Cloudflare: remove member" drives the real cloudflare.com pages in a browser, so it works whether or not cloudflare.com offers an API for this.

### What information do I need to provide?

Required: accountId, email.

### What does it return?

It returns email, status, accountId.

### Do I need to be logged in to cloudflare.com?

Yes. It acts as you on cloudflare.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for cloudflare.com.

### Does it change anything on cloudflare.com, or only read data?

It makes changes on cloudflare.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cloudflare.com/delete_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/delete_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cloudflare.com/delete_user
