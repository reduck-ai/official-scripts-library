# Uber Eats whoami (signed-in account)

Check which Uber Eats account this browser is signed in to: name and email.

- Site: ubereats.com
- Address: `reduck/ubereats.com/whoami`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Uber Eats scripts. When Uber Eats does not show the email, you get a hashed email that still identifies the account. If the browser is signed out, the run fails and asks you to sign in to ubereats.com.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ubereats.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ubereats.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional): Uber user uuid.
- `account` (string | null, optional): What the account signs in with: the email when exposed, else the phone number.
- `hashedEmail` (string | null, optional)

## FAQ

### What does "Uber Eats whoami (signed-in account)" do?

Report which Uber Eats account this browser is signed in as: the account name, the email when Uber Eats exposes it, and a hashed email that identifies the account otherwise. When the browser is signed out of Uber Eats, the run fails with a signed-out error asking you to sign in to ubereats.com.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, userId, account, evidence, loggedIn, hashedEmail.

### Do I need to be logged in to ubereats.com?

Yes. It acts as you on ubereats.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for ubereats.com.

### Does it change anything on ubereats.com, or only read data?

It only reads. It looks things up on ubereats.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ubereats.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ubereats.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ubereats.com/whoami
