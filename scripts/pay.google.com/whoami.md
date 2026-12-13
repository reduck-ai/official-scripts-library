# Google Pay whoami

Check which Google account this browser uses on Google Pay, and if it has a Google Pay payments profile.

- Site: pay.google.com
- Address: `reduck/pay.google.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Google Pay scripts. Without a payments profile, other Google Pay scripts have nothing to read. If the browser is signed out of Google, the run fails and asks you to sign in. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/pay.google.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/pay.google.com/whoami
```

## Input

It takes no input.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `hasPaymentsProfile` (boolean | null, optional): false when Google Pay sends the account to its sign-up page (no payments profile yet), so Google Pay scripts cannot read anything

## FAQ

### What does "Google Pay whoami" do?

Report which Google account this browser uses on Google Pay (email and name) and whether it has a Google Pay payments profile. Without one, Google Pay sends the account to its sign-up page and Google Pay scripts have nothing to read. When the browser is signed out of Google, the run fails with a signed-out error that asks to sign in.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, loggedIn, hasPaymentsProfile.

### Do I need to be logged in to pay.google.com?

Yes. It acts as you on pay.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for pay.google.com.

### Does it change anything on pay.google.com, or only read data?

It only reads. It looks things up on pay.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/pay.google.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pay.google.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/pay.google.com/whoami
