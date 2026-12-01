# Adobe whoami (signed-in account)

Check which Adobe account this browser is signed in to: Adobe ID, email, name, account type and country.

- Site: adobe.com
- Address: `reduck/adobe.com/whoami`
- Updated: 2026-11-30 (v4)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Adobe scripts. It tells you if the account is a personal Adobe ID or an enterprise account. If the browser is signed out, the run fails with a sign-in error. It needs a browser signed in to Adobe.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/adobe.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/adobe.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional): Adobe ID (…@AdobeID).
- `lastName` (string | null, optional)
- `firstName` (string | null, optional)
- `accountType` (string | null, optional)
- `countryCode` (string | null, optional)
- `displayName` (string | null, optional)

## FAQ

### What does "Adobe whoami (signed-in account)" do?

Report which Adobe account this browser is signed in as: the Adobe ID, email, display name, first and last name, account type (personal Adobe ID vs enterprise / federated) and country. Fails with a sign-in error when the browser is not signed in to Adobe.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, userId, evidence, lastName, loggedIn, firstName, accountType, countryCode, displayName.

### Do I need to be logged in to adobe.com?

Yes. It acts as you on adobe.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for adobe.com.

### Does it change anything on adobe.com, or only read data?

It only reads. It looks things up on adobe.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/adobe.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/adobe.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/adobe.com/whoami
