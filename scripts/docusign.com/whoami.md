# DocuSign whoami (signed-in account)

Check which DocuSign account this browser is signed in to, with its accounts, role and server.

- Site: docusign.com
- Address: `reduck/docusign.com/whoami`
- Updated: 2026-11-30 (v3)
- Author: Reduck AI (reduck)

## About

You get the user id, email, name, admin flag and permission profile, the current account and its regional server, and every account you belong to. If the browser is signed out, the run fails. Only a sign-in with "keep me signed in" is visible to runs. It needs a browser signed in to DocuSign.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/docusign.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/docusign.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)
- `userId` (string | null, optional)
- `isAdmin` (boolean | null, optional)
- `accounts` (array, optional)
- `accountId` (string | null, optional)
- `workspace` (object | null, optional)
- `apiBaseUri` (string | null, optional)
- `accountName` (string | null, optional)
- `accountIdGuid` (string | null, optional)
- `permissionProfile` (string | null, optional)

## FAQ

### What does "DocuSign whoami (signed-in account)" do?

Report which DocuSign account this browser is signed in as: the user id, email, name, admin flag and permission profile, the current account's number, id and name, its regional DocuSign server, and every account the user belongs to. When the browser is signed out, the run fails with a signed-out error that asks to sign in to DocuSign. Only a sign-in that persists in the browser ("keep me signed in") is visible to runs.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns name, email, userId, isAdmin, accounts, evidence, loggedIn, accountId, workspace, apiBaseUri, accountName, accountIdGuid, permissionProfile.

### Do I need to be logged in to docusign.com?

Yes. It acts as you on docusign.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for docusign.com.

### Does it change anything on docusign.com, or only read data?

It only reads. It looks things up on docusign.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/docusign.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/docusign.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/docusign.com/whoami
