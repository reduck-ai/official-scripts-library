# Canva login

Sign in to Canva with your Google account and get the signed-in Canva account.

- Site: canva.com
- Address: `reduck/canva.com/login_with_google`
- Updated: 2026-12-01 (v18)
- Author: Reduck AI (reduck)

## About

Run it before other Canva scripts. If the browser already has a Canva session, it returns at once. If you ask for another account than the one signed in, it stops: sign out of Canva first. It runs only on your own browser through the Reduck extension, signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canva.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canva.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the existing Canva session, or the first/only Google account when signed out.

## Output

- `url` (string, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional): The signed-in Canva account, read back from the app document (Canva embeds the session email in the /projects shell) — never an unverified echo of the `email` argument. Null only when no address could be read.

## FAQ

### What does "Canva login" do?

Log into Canva via Google SSO and land in the Canva app, returning the signed-in account as Canva reports it. If the browser already has a Canva session it returns straight away. Asking for a different account than the one already signed in is refused with a clear error; sign out of Canva first. Needs the extension-paired browser, not a managed/cloud one.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, loggedIn.

### Do I need to be logged in to canva.com?

Yes. It acts as you on canva.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for canva.com.

### Does it change anything on canva.com, or only read data?

It makes changes on canva.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canva.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canva.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canva.com/login_with_google
