# 99designs login (Google SSO via Vista)

Sign in to 99designs with your Google account and land on your account page.

- Site: 99designs.com
- Address: `reduck/99designs.com/login_with_google`
- Updated: 2026-12-07 (v11)
- Author: Reduck AI (reduck)

## About

Use it before other 99designs scripts that need a signed-in session. It signs in as you with Continue with Google and reports the account that 99designs shows. If you are already signed in, it stops at once. It never creates an account. It needs your own browser, through the Reduck extension, signed in to the Google account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/99designs.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/99designs.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first account row.

## Output

- `url` (string, required): The 99designs page the run ended on.
- `loggedIn` (boolean, required): True when 99designs is signed in at the end of the run.
- `account` (string | null, optional): The signed-in account as 99designs itself reports it (its full name, since the site renders no email), never an echo of the email argument. Null when the page shows none.

## FAQ

### What does "99designs login (Google SSO via Vista)" do?

Log into 99designs (which signs in through a Vista account) with Continue with Google, picking the given Google account, and land on the 99designs account page (the country site, e.g. 99designs.fr). Returns straight away if already signed in, and reports the account 99designs itself shows. Never creates an account: a Vista / 99designs sign-up screen stops the run with a named error. Needs the extension-paired browser with that Google account signed in.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, loggedIn.

### Do I need to be logged in to 99designs.com?

No. It only uses pages of 99designs.com that are reachable without signing in.

### Does it change anything on 99designs.com, or only read data?

It makes changes on 99designs.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/99designs.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/99designs.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/99designs.com/login_with_google
