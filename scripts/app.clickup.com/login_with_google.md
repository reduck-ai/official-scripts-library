# ClickUp login (Google SSO)

Sign in to ClickUp with your Google account and open your workspace.

- Site: app.clickup.com
- Address: `reduck/app.clickup.com/login_with_google`
- Updated: 2026-12-01 (v5)
- Author: Reduck AI (reduck)

## About

Run it before other ClickUp scripts when the browser is signed out. It picks the Google account you give. If you are already signed in, it stops at once and tells you which ClickUp account is signed in. It needs a browser signed in to that Google account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.clickup.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.clickup.com/login_with_google
```

## Input

- `email` (string, required): The Google account (email) to sign in to ClickUp with.

## Output

- `already` (boolean, required)
- `loggedIn` (boolean, required)
- `name` (string | null, optional)
- `account` (string | null, optional)

## FAQ

### What does "ClickUp login (Google SSO)" do?

Log into ClickUp with Continue with Google, picking the given Google account, and land in your ClickUp workspace. Returns straight away if already signed in, and reports the ClickUp account that is signed in. Needs a browser that is already signed in to that Google account.

### What information do I need to provide?

Required: email.

### What does it return?

It returns name, account, already, loggedIn.

### Do I need to be logged in to app.clickup.com?

Yes. It acts as you on app.clickup.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for app.clickup.com.

### Does it change anything on app.clickup.com, or only read data?

It makes changes on app.clickup.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.clickup.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.clickup.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.clickup.com/login_with_google
