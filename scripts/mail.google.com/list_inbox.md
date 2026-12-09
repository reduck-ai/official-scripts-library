# List Gmail inbox

Automatically list Gmail inbox on mail.google.com. Get the messages on the first page of your Gmail inbox, with sender, subject, snippet and date.

- Site: mail.google.com
- Address: `reduck/mail.google.com/list_inbox`
- Updated: 2026-11-30 (v9)
- Author: Reduck AI (reduck)

## About

Use it for a quick look at new mail. Each row also says if the message is unread, starred or has an attachment. It reads only the first page, about 50 rows, and it cannot go to the next pages. You can choose another signed-in account. It needs a browser signed in to Gmail.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mail.google.com/list_inbox`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mail.google.com/list_inbox
```

## Input

- `account` (string, optional): Optional Google account whose inbox to list, for a browser signed into several: its email address, or a bare mailbox index such as "2". Omit for the first account (u/0).

## Output

- `rows` (array, required)
- `folder` (string | null, required)
- `total` (string | null, optional): Range/count line as rendered, e.g. '1-50 of 240'.

## FAQ

### What does "List Gmail inbox" do?

List the messages on the first page of the Gmail inbox. Requires an authenticated mail.google.com session. Returns folder, total (the range line as rendered, e.g. "1–50 of 240") and rows of sender, subject, snippet, date plus the unread / starred / hasAttachment flags. Covers only the first inbox page (up to ~50 rows as Gmail renders it); there is no pagination. An empty inbox returns an empty rows list. Pass account to list another signed-in account's inbox.

### How do I automatically list Gmail inbox on mail.google.com?

Ask an AI agent connected to Reduck to run reduck/mail.google.com/list_inbox, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mail.google.com/list_inbox

### Is there a mail.google.com API to list Gmail inbox?

You do not need one. "List Gmail inbox" drives the real mail.google.com pages in a browser, so it works whether or not mail.google.com offers an API for this.

### What information do I need to provide?

Optional: account.

### What does it return?

It returns rows, total, folder.

### Do I need to be logged in to mail.google.com?

Yes. It acts as you on mail.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for mail.google.com.

### Does it change anything on mail.google.com, or only read data?

It only reads. It looks things up on mail.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mail.google.com/list_inbox, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mail.google.com/list_inbox

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mail.google.com/list_inbox
