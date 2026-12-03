# Invite Asana team member

Automatically invite Asana team member on asana.com. Invite a person to an Asana team by email.

- Site: asana.com
- Address: `reduck/asana.com/create_user`
- Updated: 2026-12-01 (v15)
- Author: Reduck AI (reduck)

## About

Use it to add a new colleague to a team. It sends the invitation as you. The person joins as a member; use the change_role script after to change the role. It needs a browser signed in to Asana, with team admin rights.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asana.com/create_user`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asana.com/create_user
```

## Input

- `email` (string, required): Email address to invite into the team. Must be a well-formed address — Asana's UI silently autocompletes bare usernames to '<input>@<org-domain>', so malformed input is rejected rather than sending an unintended invite.
- `teamName` (string, required): Team name as shown in the sidebar (case-insensitive substring match).

## Output

- `team` (string, required)
- `email` (string, required)
- `invited` (boolean, required)

## FAQ

### What does "Invite Asana team member" do?

Invite a person into an Asana team by email, via Team Settings > Members > "Invite to team". New invites join as Member (guests from outside the org's domain cannot be made Team admin at invite time — use change_role afterward for domain members). Requires login and team-admin permission.

### How do I automatically invite Asana team member on asana.com?

Ask an AI agent connected to Reduck to run reduck/asana.com/create_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asana.com/create_user

### Is there a asana.com API to invite Asana team member?

You do not need one. "Invite Asana team member" drives the real asana.com pages in a browser, so it works whether or not asana.com offers an API for this.

### What information do I need to provide?

Required: teamName, email.

### What does it return?

It returns team, email, invited.

### Do I need to be logged in to asana.com?

Yes. It acts as you on asana.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for asana.com.

### Does it change anything on asana.com, or only read data?

It makes changes on asana.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asana.com/create_user, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asana.com/create_user

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asana.com/create_user
