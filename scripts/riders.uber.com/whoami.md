# Uber whoami (signed-in rider account)

Check which Uber rider account this browser is signed in to: rider id, name, email and phone number.

- Site: riders.uber.com
- Address: `reduck/riders.uber.com/whoami`
- Updated: 2026-11-30 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Uber scripts. If the browser is signed out, the run fails and asks you to sign in to riders.uber.com. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/riders.uber.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/riders.uber.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `phone` (string | null, optional)
- `userId` (string | null, optional): The rider's Uber uuid.
- `lastName` (string | null, optional)
- `firstName` (string | null, optional)

## FAQ

### What does "Uber whoami (signed-in rider account)" do?

Report which Uber rider account this browser is signed in as: the rider id, first and last name, email and phone number. If the browser is not signed in to Uber, the run fails with a signed-out error that asks you to sign in to riders.uber.com; loggedIn is true on every answer.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, phone, userId, evidence, lastName, loggedIn, firstName.

### Do I need to be logged in to riders.uber.com?

Yes. It acts as you on riders.uber.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for riders.uber.com.

### Does it change anything on riders.uber.com, or only read data?

It only reads. It looks things up on riders.uber.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/riders.uber.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/riders.uber.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/riders.uber.com/whoami
