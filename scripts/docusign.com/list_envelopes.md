# DocuSign — list envelopes

Automatically list envelopes on docusign.com. List the envelopes on your DocuSign account, with their status, sender and dates, plus your folders.

- Site: docusign.com
- Address: `reduck/docusign.com/list_envelopes`
- Updated: 2026-12-01 (v2)
- Author: Reduck AI (reduck)

## About

Use it to see which documents were sent for signature and where each one stands. For each envelope you get its id, subject, status, sender and its created, sent, completed and last changed dates. It reads only the first page of the last 6 months, and it gives the item count of each folder. It changes nothing. It needs a browser signed in to DocuSign.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/docusign.com/list_envelopes`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/docusign.com/list_envelopes
```

## Input

- `startPosition` (integer, optional): Index of the first envelope to return (DocuSign pages by 25). Pass the previous result's nextStartPosition to get the next page.

## Output

- `total` (integer, required)
- `folders` (array, required)
- `envelopes` (array, required)
- `nextStartPosition` (integer | null, required): startPosition of the next page; null on the last page.

## FAQ

### What does "DocuSign — list envelopes" do?

List the envelopes (documents sent for signature) on the signed-in DocuSign account's Agreements page — the last 6 months, first page: each envelope's id, subject, status, sender, and created / sent / completed / last-modified dates — plus the account's folders (Drafts, Inbox, Sent, Deleted…) with their item counts. Read-only; signed out is a clear error. An account with no envelopes returns an empty list.

### How do I automatically list envelopes on docusign.com?

Ask an AI agent connected to Reduck to run reduck/docusign.com/list_envelopes, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/docusign.com/list_envelopes

### Is there a docusign.com API to list envelopes?

You do not need one. "DocuSign — list envelopes" drives the real docusign.com pages in a browser, so it works whether or not docusign.com offers an API for this.

### What information do I need to provide?

Optional: startPosition.

### What does it return?

It returns total, folders, envelopes, nextStartPosition.

### Do I need to be logged in to docusign.com?

Yes. It acts as you on docusign.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for docusign.com.

### Does it change anything on docusign.com, or only read data?

It only reads. It looks things up on docusign.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/docusign.com/list_envelopes, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/docusign.com/list_envelopes

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/docusign.com/list_envelopes
