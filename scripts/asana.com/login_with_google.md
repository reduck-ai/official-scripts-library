# Asana login

Sign in to Asana with your Google account.

- Site: asana.com
- Address: `reduck/asana.com/login_with_google`
- Updated: 2026-12-01 (v11)
- Author: Reduck AI (reduck)

## About

Run it before other Asana scripts. It picks the Google account, or the email you give, accepts the Google consent screen and opens Asana. It needs a browser already signed in to Google. It does not work in cloud browsers.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asana.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asana.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first account offered, or the existing Asana session if one is present.

## Output

- `url` (string, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional)

## FAQ

### What does "Asana login" do?

Log into Asana via Google SSO. Picks the Google account (optional email arg), clears the Google consent screen, and lands in Asana. Requires an active Google session in the browser; not available on cloud/managed browsers.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, loggedIn.

### Do I need to be logged in to asana.com?

Yes. It acts as you on asana.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for asana.com.

### Does it change anything on asana.com, or only read data?

It makes changes on asana.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asana.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asana.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asana.com/login_with_google
