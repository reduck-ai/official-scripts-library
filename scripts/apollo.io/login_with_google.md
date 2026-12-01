# Apollo login (Google SSO)

Sign in to Apollo.io with your Google account and land on the Apollo home page.

- Site: apollo.io
- Address: `reduck/apollo.io/login_with_google`
- Updated: 2026-11-30 (v6)
- Author: Reduck AI (reduck)

## About

Run it before other Apollo scripts so the browser is signed in. It clicks Sign in with Google, picks the Google account and accepts the consent screen for you. If you are already signed in, it returns at once. It tells you which Apollo account is signed in. You can choose which Google account to use. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/apollo.io/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/apollo.io/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first account listed.

## Output

- `url` (string, required)
- `already` (boolean, required): true when an Apollo session already existed and no sign-in was needed
- `loggedIn` (boolean, required)
- `account` (string | null, optional)

## FAQ

### What does "Apollo login (Google SSO)" do?

Log into Apollo.io with Sign in with Google, handling the Google account chooser and consent screen, and land on the Apollo home. Returns straight away if you are already signed in, and reports the Apollo account that is signed in. Optionally pass which Google account to use. Needs a browser that is already signed in to Google.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, already, loggedIn.

### Do I need to be logged in to apollo.io?

No. It only uses pages of apollo.io that are reachable without signing in.

### Does it change anything on apollo.io, or only read data?

It makes changes on apollo.io, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/apollo.io/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/apollo.io/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/apollo.io/login_with_google
