# DigitalOcean whoami (signed-in account)

Check which DigitalOcean account this browser is signed in to: email and name.

- Site: digitalocean.com
- Address: `reduck/digitalocean.com/whoami`
- Updated: 2026-11-30 (v2)
- Author: Reduck AI (reduck)

## About

A quick check to run before other DigitalOcean scripts. If the browser is signed out, it tells you so as a normal answer, not as an error. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/digitalocean.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/digitalocean.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "DigitalOcean whoami (signed-in account)" do?

Report which DigitalOcean account this browser is signed in as: the account email and name. Being signed out is reported as a normal answer (loggedIn false), not an error, so it can be used to check a session before running other DigitalOcean scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, evidence, loggedIn.

### Do I need to be logged in to digitalocean.com?

Yes. It acts as you on digitalocean.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for digitalocean.com.

### Does it change anything on digitalocean.com, or only read data?

It only reads. It looks things up on digitalocean.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/digitalocean.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/digitalocean.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/digitalocean.com/whoami
