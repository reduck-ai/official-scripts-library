# Atlassian Admin whoami (signed-in account)

Check which Atlassian account the Atlassian admin console uses in this browser: name, email and account id.

- Site: admin.atlassian.com
- Address: `reduck/admin.atlassian.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Atlassian Admin scripts. If the browser is signed out, the run fails and asks you to sign in. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/admin.atlassian.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/admin.atlassian.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `id` (string | null, optional)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)

## FAQ

### What does "Atlassian Admin whoami (signed-in account)" do?

Report which Atlassian account the Atlassian admin console is signed in as in this browser: the account id, email and name. When the browser is signed out, it fails with a sign-in error that says to sign in and retry.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, name, email, userId, evidence, loggedIn.

### Do I need to be logged in to admin.atlassian.com?

Yes. It acts as you on admin.atlassian.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for admin.atlassian.com.

### Does it change anything on admin.atlassian.com, or only read data?

It only reads. It looks things up on admin.atlassian.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/admin.atlassian.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/admin.atlassian.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/admin.atlassian.com/whoami
