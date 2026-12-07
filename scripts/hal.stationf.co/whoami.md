# Station F HAL whoami (signed-in account)

Check which Station F HAL account this browser is signed in to, by its email.

- Site: hal.stationf.co
- Address: `reduck/hal.stationf.co/whoami`
- Updated: 2026-11-30 (v5)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Station F HAL scripts. If the browser is signed out, the run fails and asks you to sign in to hal.stationf.co. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hal.stationf.co/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hal.stationf.co/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `email` (string | null, optional)

## FAQ

### What does "Station F HAL whoami (signed-in account)" do?

Report which Station F HAL account this browser is signed in as: the account email. When the browser is signed out of HAL, the run fails with a signed-out error asking you to sign in to hal.stationf.co.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, evidence, loggedIn.

### Do I need to be logged in to hal.stationf.co?

Yes. It acts as you on hal.stationf.co: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for hal.stationf.co.

### Does it change anything on hal.stationf.co, or only read data?

It only reads. It looks things up on hal.stationf.co and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hal.stationf.co/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hal.stationf.co/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hal.stationf.co/whoami
