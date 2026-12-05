# Renew an evidence with a new file (Drata)

Add a new file to an evidence in your Drata evidence library, as a new current artifact.

- Site: drata.com
- Address: `reduck/drata.com/renew_evidence`
- Updated: 2026-12-04 (v14)
- Author: Reduck AI (reduck)

## About

Use it to renew an evidence with a new document. You can set the creation date, which is today by default. The files that were current stay current until you archive them. You get the new artifact's name and date, and the evidence's status and renewal date when Drata gives them. It changes your Drata data as you. It needs a browser signed in to Drata.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/drata.com/renew_evidence`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/drata.com/renew_evidence
```

## Input

- `file` (string, required): The new artifact file (PDF, PNG, DOCX, XLSX, CSV, TXT, ZIP...).
- `fileName` (string, required): Name the file gets in Drata, with its extension, e.g. dependabot-2026-q4.png.
- `evidenceId` (integer, required): Evidence id, as in .../compliance/evidence/<id>/current-artifacts (list_expiring_evidence returns it).
- `creationDate` (string, optional): Artifact creation date, yyyy-mm-dd. Defaults to today.
- `workspacePath` (string, optional): Workspace path of the app URL. Defaults to the one the app opens.

## Output

- `renewed` (boolean, required)
- `evidenceId` (integer, required)
- `status` (string | null, optional)
- `current` (object | null, optional)
- `evidenceName` (string | null, optional)

## FAQ

### What does "Renew an evidence with a new file (Drata)" do?

Adds a new file to an evidence of the Drata evidence library as a new current artifact, with the creation date you give (today by default). Artifacts that were already current stay current until they are archived. Returns the new artifact's name and creation date, and the evidence's status and renewal date when Drata reports them. Requires being signed in to Drata.

### What information do I need to provide?

Required: evidenceId, file, fileName. Optional: creationDate, workspacePath.

### What does it return?

It returns status, current, renewed, evidenceId, evidenceName.

### Do I need to be logged in to drata.com?

Yes. It acts as you on drata.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for drata.com.

### Does it change anything on drata.com, or only read data?

It makes changes on drata.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/drata.com/renew_evidence, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/drata.com/renew_evidence

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/drata.com/renew_evidence
