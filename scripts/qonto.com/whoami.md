# Qonto whoami (signed-in account)

Check which Qonto account this browser is signed in to: the account email.

- Site: qonto.com
- Address: `reduck/qonto.com/whoami`
- Updated: 2026-11-30 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Qonto scripts. If the browser is signed out, it tells you so as a normal answer, not as an error. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/qonto.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/qonto.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `email` (string | null, optional)

## FAQ

### What does "Qonto whoami (signed-in account)" do?

Report which Qonto account this browser is signed in as: the account email. Being signed out is reported as a normal answer (loggedIn false), not an error, so it can be used to check a session before running other Qonto scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, evidence, loggedIn.

### Do I need to be logged in to qonto.com?

Yes. It acts as you on qonto.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for qonto.com.

### Does it change anything on qonto.com, or only read data?

It only reads. It looks things up on qonto.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/qonto.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/qonto.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/qonto.com/whoami
