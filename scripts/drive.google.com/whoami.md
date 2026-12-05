# Google Drive whoami (signed-in account)

Check which Google account is signed in to Google Drive in this browser: email and name.

- Site: drive.google.com
- Address: `reduck/drive.google.com/whoami`
- Updated: 2026-12-03 (v15)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Google Drive scripts. If no Google account is signed in, the run fails and asks you to sign in to Drive. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/drive.google.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/drive.google.com/whoami
```

## Input

- `authuser` (string, optional): Which signed-in Google account to use, by its email address or its index (0 for the first). Omit for Google's default account.

## Output

- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `email` (string | null, optional)

## FAQ

### What does "Google Drive whoami (signed-in account)" do?

Returns the Google account signed in to Google Drive (email and name). If no Google account is signed in, the run fails with a signed-out error that says to sign in to Drive, so it can be used to check a session before running other Drive scripts.

### What information do I need to provide?

Optional: authuser.

### What does it return?

It returns name, email, loggedIn.

### Do I need to be logged in to drive.google.com?

Yes. It acts as you on drive.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for drive.google.com.

### Does it change anything on drive.google.com, or only read data?

It only reads. It looks things up on drive.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/drive.google.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/drive.google.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/drive.google.com/whoami
