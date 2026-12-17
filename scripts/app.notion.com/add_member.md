# Invite workspace member (Notion)

Automatically invite workspace member (Notion) on app.notion.com. Invite someone to your Notion workspace by email, with a role, and check that the invite arrived.

- Site: app.notion.com
- Address: `reduck/app.notion.com/add_member`
- Updated: 2026-12-16 (v32)
- Author: Reduck AI (reduck)

## About

By default it runs as a test: it fills the invite form and cancels. Set the test option to off to send the invite as you. The Member role needs a paid Notion plan. It acts on the workspace open in the browser. It needs a browser signed in to Notion with the right to invite.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.notion.com/add_member`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.notion.com/add_member
```

## Input

- `email` (string, required): Email address to invite
- `role` (string, optional): Role to grant. Default "Restricted member". "Member" is not supported here — it requires a paid Notion Plus plan/seat and would otherwise open a billing dialog.
- `dryRun` (boolean, optional): If true (default), fills the invite form then clicks Cancel without sending. Set false to actually send the invite.
- `message` (string, optional): Optional note to include with the invite

## Output

- `role` (string, required): The role asked for. It is not applied to someone who is already in the workspace.
- `sent` (boolean, required)
- `email` (string, required)
- `dryRun` (boolean, required)
- `after` (object, optional)
- `found` (boolean, optional)
- `before` (object, optional)
- `foundIn` (string | null, optional)
- `already_member` (boolean, optional): True when the email was in the workspace before this run: no invite was sent.
- `verifiedNoInvite` (boolean, optional)

## FAQ

### What does "Invite workspace member (Notion)" do?

Invite someone to a Notion workspace by email, with a chosen role and built-in verification. Records the People page before and after, returning invited / verified — proof the invite actually landed. Someone who is already in the workspace is not invited again: the run returns already_member true and sent false, and leaves their role as it is. dryRun (default true) fills the invite form and cancels without sending; set it to false to actually send the invite. Role defaults to "Restricted member" (available on all plans); "Workspace owner" is also supported. The "Member" role requires a paid Notion Plus plan and is rejected up front rather than silently opening a billing/upgrade dialog. Acts on the workspace currently active in the browser, so there is no workspace name to pass. Requires being signed into Notion with permission to invite members.

### How do I automatically invite workspace member (Notion) on app.notion.com?

Ask an AI agent connected to Reduck to run reduck/app.notion.com/add_member, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.notion.com/add_member

### Is there a app.notion.com API to invite workspace member (Notion)?

You do not need one. "Invite workspace member (Notion)" drives the real app.notion.com pages in a browser, so it works whether or not app.notion.com offers an API for this.

### What information do I need to provide?

Required: email. Optional: role, dryRun, message.

### What does it return?

It returns role, sent, after, email, found, before, dryRun, foundIn, already_member, verifiedNoInvite.

### Do I need to be logged in to app.notion.com?

Yes. It acts as you on app.notion.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for app.notion.com.

### Does it change anything on app.notion.com, or only read data?

It makes changes on app.notion.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.notion.com/add_member, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.notion.com/add_member

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.notion.com/add_member
