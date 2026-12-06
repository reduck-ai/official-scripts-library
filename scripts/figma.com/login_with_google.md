# Figma login

Sign in to Figma with your Google account and land on your Figma files.

- Site: figma.com
- Address: `reduck/figma.com/login_with_google`
- Updated: 2026-12-01 (v9)
- Author: Reduck AI (reduck)

## About

Use it before other Figma scripts when the browser is signed out. It goes through the Google sign-in window and opens the Figma files dashboard. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/figma.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/figma.com/login_with_google
```

## Input

- `email` (string, optional): Google account to pick in the chooser. Omit to use the first/only account. When the browser already has a Figma session belonging to someone else, the run is refused rather than signing that account out.

## Output

- `url` (string, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional)
- `accountName` (string | null, optional)

## FAQ

### What does "Figma login" do?

Log into Figma via Google SSO, driving the OAuth popup and landing in the Figma files dashboard.

### What information do I need to provide?

Optional: email.

### What does it return?

It returns url, account, loggedIn, accountName.

### Do I need to be logged in to figma.com?

Yes. It acts as you on figma.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for figma.com.

### Does it change anything on figma.com, or only read data?

It makes changes on figma.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/figma.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/figma.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/figma.com/login_with_google
