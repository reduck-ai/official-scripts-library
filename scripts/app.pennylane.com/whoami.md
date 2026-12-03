# Pennylane whoami (signed-in account)

Check which Pennylane account this browser is signed in to: email and name.

- Site: app.pennylane.com
- Address: `reduck/app.pennylane.com/whoami`
- Updated: 2026-12-01 (v2)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Pennylane scripts. If the browser is signed out, the answer says so and the run does not fail.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.pennylane.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "Pennylane whoami (signed-in account)" do?

Report which Pennylane account this browser is signed in as: email and name from the app's own users/me. Being signed out is reported as a normal answer (loggedIn false), not an error, so it can be used to check a session before running other Pennylane scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn.

### Do I need to be logged in to app.pennylane.com?

Yes. It acts as you on app.pennylane.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for app.pennylane.com.

### Does it change anything on app.pennylane.com, or only read data?

It only reads. It looks things up on app.pennylane.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.pennylane.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.pennylane.com/whoami
