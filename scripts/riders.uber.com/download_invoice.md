# Download Uber trip invoice PDF

Automatically download Uber trip invoice PDF on riders.uber.com. Download the invoice PDF of one Uber trip.

- Site: riders.uber.com
- Address: `reduck/riders.uber.com/download_invoice`
- Updated: 2026-12-01 (v8)
- Author: Reduck AI (reduck)

## About

Give it the trip id from the list_trips script. It saves the PDF and gives you its file name and where it is, so you can read or move it. Some trips, such as canceled rides with no charge, have no invoice, and the run fails. It needs a browser signed in to Uber.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/riders.uber.com/download_invoice`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/riders.uber.com/download_invoice
```

## Input

- `tripId` (string, required): Trip uuid, e.g. 01234567-89ab-cdef-0123-456789abcdef

## Output

- `filename` (string, required): The file's name as Uber serves it (<uuid>_<uuid>.pdf).
- `url` (string, optional): On a managed browser, a link to the PDF bytes (the file is not on your machine).
- `path` (string, optional): Where the PDF is saved on the machine running the browser (on a paired Chrome, its downloads folder). Read or move the file from there.

## FAQ

### What does "Download Uber trip invoice PDF" do?

Download one Uber trip's invoice PDF (trip page > Download Invoice) by tripId (uuid from riders.uber.com/list_trips). Returns the file's filename and the path where the browser saved it (or a url to it on a managed browser), so you can read or move the PDF directly. Trips without an invoice (e.g. canceled €0.00 rides) have no Download Invoice affordance and fail loudly.

### How do I automatically download Uber trip invoice PDF on riders.uber.com?

Ask an AI agent connected to Reduck to run reduck/riders.uber.com/download_invoice, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/riders.uber.com/download_invoice

### Is there a riders.uber.com API to download Uber trip invoice PDF?

You do not need one. "Download Uber trip invoice PDF" drives the real riders.uber.com pages in a browser, so it works whether or not riders.uber.com offers an API for this.

### What information do I need to provide?

Required: tripId.

### What does it return?

It returns url, path, filename.

### Do I need to be logged in to riders.uber.com?

Yes. It acts as you on riders.uber.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for riders.uber.com.

### Does it change anything on riders.uber.com, or only read data?

It only reads. It looks things up on riders.uber.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/riders.uber.com/download_invoice, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/riders.uber.com/download_invoice

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/riders.uber.com/download_invoice
