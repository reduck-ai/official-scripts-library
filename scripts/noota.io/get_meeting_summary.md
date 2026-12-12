# Noota – Get meeting AI report

Automatically get meeting AI report on noota.io. Get the AI report of a Noota meeting, section by section.

- Site: noota.io
- Address: `reduck/noota.io/get_meeting_summary`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to share or reuse the notes of a meeting. Give it the exact title of the meeting. You get the headings, paragraphs, lists and tables of the report, in their order on the page. It needs a browser signed in to Noota.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/noota.io/get_meeting_summary`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/noota.io/get_meeting_summary
```

## Input

- `title` (string, required): Exact title of the meeting, as shown in the Noota meetings list.

## Output

- `title` (string, required)
- `sections` (array, required)
- `shareUrl` (string, required)

## FAQ

### What does "Noota – Get meeting AI report" do?

Opens one of your Noota meetings by its exact title and returns its AI-generated report as structured sections (headings, paragraphs, lists and tables), in the order they appear.

### How do I automatically get meeting AI report on noota.io?

Ask an AI agent connected to Reduck to run reduck/noota.io/get_meeting_summary, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/noota.io/get_meeting_summary

### Is there a noota.io API to get meeting AI report?

You do not need one. "Noota – Get meeting AI report" drives the real noota.io pages in a browser, so it works whether or not noota.io offers an API for this.

### What information do I need to provide?

Required: title.

### What does it return?

It returns title, sections, shareUrl.

### Do I need to be logged in to noota.io?

Yes. It acts as you on noota.io: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for noota.io.

### Does it change anything on noota.io, or only read data?

It only reads. It looks things up on noota.io and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/noota.io/get_meeting_summary, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/noota.io/get_meeting_summary

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/noota.io/get_meeting_summary
