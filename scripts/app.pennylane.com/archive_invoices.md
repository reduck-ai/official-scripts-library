# Archive Pennylane supplier invoices

Automatically archive Pennylane supplier invoices on app.pennylane.com. Archive one or more Pennylane supplier invoices by id, with a dry run by default.

- Site: app.pennylane.com
- Address: `reduck/app.pennylane.com/archive_invoices`
- Updated: 2026-12-01 (v16)
- Author: Reduck AI (reduck)

## About

The dry run, on by default, opens each archive confirmation and cancels it, so nothing is archived. Turn it off to archive the invoices as you and check them after. For each invoice you get its label, amount and result, with a warning when it is matched to a bank transaction (archiving removes that match) or is already archived. It needs a browser signed in to Pennylane.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.pennylane.com/archive_invoices`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/archive_invoices
```

## Input

- `companyId` (integer | string, required): Pennylane company id, the number in the app URL at /companies/<id>/supplier_invoices.
- `invoiceIds` (array, required): Invoice ids (as returned by list_invoices) to archive.
- `dryRun` (boolean, optional): true (default): select row + open modal + cancel, no archive. false: confirm the archive.

## Output

- `dryRun` (boolean, optional)
- `results` (array, optional)
- `archivedCount` (number, optional)

## FAQ

### What does "Archive Pennylane supplier invoices" do?

Archive one or more Pennylane supplier invoices by id, from any tab. With dryRun (default true) each invoice is only previewed: its archive confirmation is opened, then cancelled, so nothing is archived; dryRun false confirms and reads the invoice back to check it is archived. Returns, per invoice, whether it was found, its label and amount, whether it was archived, and a warning when it is matched to a bank transaction (archiving removes that match), already archived, or shares its number or amount with too many invoices to be singled out. Fails with a sign-in error when the browser is not signed in to Pennylane.

### How do I automatically archive Pennylane supplier invoices on app.pennylane.com?

Ask an AI agent connected to Reduck to run reduck/app.pennylane.com/archive_invoices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/archive_invoices

### Is there a app.pennylane.com API to archive Pennylane supplier invoices?

You do not need one. "Archive Pennylane supplier invoices" drives the real app.pennylane.com pages in a browser, so it works whether or not app.pennylane.com offers an API for this.

### What information do I need to provide?

Required: companyId, invoiceIds. Optional: dryRun.

### What does it return?

It returns dryRun, results, archivedCount.

### Do I need to be logged in to app.pennylane.com?

Yes. It acts as you on app.pennylane.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for app.pennylane.com.

### Does it change anything on app.pennylane.com, or only read data?

It makes changes on app.pennylane.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.pennylane.com/archive_invoices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/archive_invoices

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.pennylane.com/archive_invoices
