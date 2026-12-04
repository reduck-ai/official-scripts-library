# Cloudflare whoami (signed-in account)

Check which Cloudflare account this browser is signed in to: email, name and user id.

- Site: cloudflare.com
- Address: `reduck/cloudflare.com/whoami`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Cloudflare scripts. If the browser is signed out, it says so, and this is not an error. The name is empty when the profile has none. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cloudflare.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `id` (string | null, optional)
- `email` (string | null, optional)
- `displayName` (string | null, optional)

## FAQ

### What does "Cloudflare whoami (signed-in account)" do?

Report which Cloudflare account this browser is signed in as: email, display name (first + last name from the profile; null when none is set) and user id, from the dashboard's own user API. Being signed out is a normal answer (loggedIn false), not an error.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns id, email, loggedIn, displayName.

### Do I need to be logged in to cloudflare.com?

Yes. It acts as you on cloudflare.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for cloudflare.com.

### Does it change anything on cloudflare.com, or only read data?

It only reads. It looks things up on cloudflare.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cloudflare.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cloudflare.com/whoami
