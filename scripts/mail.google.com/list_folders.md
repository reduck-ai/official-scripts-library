# List Gmail labels / folders

Automatically list Gmail labels / folders on mail.google.com. List your Gmail labels and folders, with their unread counts.

- Site: mail.google.com
- Address: `reduck/mail.google.com/list_folders`
- Updated: 2026-12-01 (v9)
- Author: Reduck AI (reduck)

## About

Use it to see how a mailbox is organized before you search or sort mail. It shows which are Gmail's own folders, such as Inbox, Sent or Spam, and which are labels that you made. It needs a browser signed in to Gmail.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mail.google.com/list_folders`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mail.google.com/list_folders
```

## Input

- `account` (string, optional): Google account to list: its email address, or a bare mailbox index such as "2". An address not signed in to this browser is refused. Omit for the first account (u/0).

## Output

- `count` (integer, required)
- `folders` (array, required)

## FAQ

### What does "List Gmail labels / folders" do?

List the Gmail labels and system folders visible to the account, with their unread counts where Gmail shows one. Distinguishes system folders (Inbox, Sent, Drafts, Spam, Bin...) from user-created labels.

### How do I automatically list Gmail labels / folders on mail.google.com?

Ask an AI agent connected to Reduck to run reduck/mail.google.com/list_folders, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mail.google.com/list_folders

### Is there a mail.google.com API to list Gmail labels / folders?

You do not need one. "List Gmail labels / folders" drives the real mail.google.com pages in a browser, so it works whether or not mail.google.com offers an API for this.

### What information do I need to provide?

Optional: account.

### What does it return?

It returns count, folders.

### Do I need to be logged in to mail.google.com?

Yes. It acts as you on mail.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for mail.google.com.

### Does it change anything on mail.google.com, or only read data?

It only reads. It looks things up on mail.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mail.google.com/list_folders, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mail.google.com/list_folders

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mail.google.com/list_folders
