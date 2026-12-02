# Shopify store admin login (Google SSO)

Sign in to a Shopify store admin with Google and open the store.

- Site: admin.shopify.com
- Address: `reduck/admin.shopify.com/login_with_google`
- Updated: 2026-12-01 (v9)
- Author: Reduck AI (reduck)

## About

Give it the store handle. It clicks Continue with Google, picks the account, skips the passkey prompt if one shows, then opens the store admin. Run it before other Shopify admin scripts. It needs a browser that can sign in to Shopify with your Google account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/admin.shopify.com/login_with_google`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/admin.shopify.com/login_with_google
```

## Input

- `store` (string, required): Shopify store handle as it appears in admin.shopify.com/store/<store> (e.g. "my-shop"). Must be a store your Google account can access.
- `email` (string, optional): Google account to pick in the chooser. Required when more than one Google account is signed in on the browser; omit only when there is exactly one.

## Output

- `url` (string, required)
- `store` (string, required)
- `loggedIn` (boolean, required)
- `account` (string | null, optional)
- `already` (boolean, optional): true if a Shopify session already existed (no Google click needed)

## FAQ

### What does "Shopify store admin login (Google SSO)" do?

Log into a Shopify store admin via Google SSO — clicks 'Continue with Google' on accounts.shopify.com, picks the account, skips the passkey-enrollment prompt if shown, then opens admin.shopify.com/store/<store>. Pass the store handle.

### What information do I need to provide?

Required: store. Optional: email.

### What does it return?

It returns url, store, account, already, loggedIn.

### Do I need to be logged in to admin.shopify.com?

Yes. It acts as you on admin.shopify.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for admin.shopify.com.

### Does it change anything on admin.shopify.com, or only read data?

It makes changes on admin.shopify.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/admin.shopify.com/login_with_google, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/admin.shopify.com/login_with_google

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/admin.shopify.com/login_with_google
