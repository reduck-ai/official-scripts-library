# Remove team member (Stripe)

Automatically remove team member (Stripe) on dashboard.stripe.com. Remove a member from your Stripe team by email, or cancel their invitation.

- Site: dashboard.stripe.com
- Address: `reduck/dashboard.stripe.com/delete_user`
- Updated: 2026-11-30 (v7)
- Author: Reduck AI (reduck)

## About

Use it when someone leaves your team. It reads the team list before and after, so it tells you whether the person is gone and whether anyone else changed. By default it stops at the confirmation and removes nobody: set dry run to false to remove for real. You cannot remove the account owner. It needs a browser signed in to Stripe with team permissions.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dashboard.stripe.com/delete_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dashboard.stripe.com/delete_user
```

## Input

- `email` (string, required): Email address of the team member or pending invite to remove.
- `dryRun` (boolean, optional): When true (the default) the confirmation dialog is opened, checked against the target email, then dismissed without removing. Set false to actually remove.

## Output

- `email` (string, required)
- `found` (boolean, required)
- `dryRun` (boolean, required)
- `removed` (boolean, required)
- `role` (string | null, optional)
- `after` (object, optional)
- `before` (object, optional)
- `verified` (boolean, optional)
- `lastSignIn` (string | null, optional)
- `collateralLoss` (array, optional)
- `wasPendingInvite` (boolean | null, optional)

## FAQ

### What does "Remove team member (Stripe)" do?

Remove a member from a Stripe team by email, or cancel an invitation they never accepted. It reads the team list before and after, so it reports whether the person is gone and whether anyone else changed, along with their role and last sign-in. It only removes the person the confirmation names. By default it stops at the confirmation without removing; set dryRun to false to remove. The account owner cannot be removed. Requires being signed into Stripe with team permissions.

### How do I automatically remove team member (Stripe) on dashboard.stripe.com?

Ask an AI agent connected to Reduck to run reduck/dashboard.stripe.com/delete_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dashboard.stripe.com/delete_user

### Is there a dashboard.stripe.com API to remove team member (Stripe)?

You do not need one. "Remove team member (Stripe)" drives the real dashboard.stripe.com pages in a browser, so it works whether or not dashboard.stripe.com offers an API for this.

### What information do I need to provide?

Required: email. Optional: dryRun.

### What does it return?

It returns role, after, email, found, before, dryRun, removed, verified, lastSignIn, collateralLoss, wasPendingInvite.

### Do I need to be logged in to dashboard.stripe.com?

Yes. It acts as you on dashboard.stripe.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for dashboard.stripe.com.

### Does it change anything on dashboard.stripe.com, or only read data?

It makes changes on dashboard.stripe.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dashboard.stripe.com/delete_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dashboard.stripe.com/delete_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dashboard.stripe.com/delete_user
