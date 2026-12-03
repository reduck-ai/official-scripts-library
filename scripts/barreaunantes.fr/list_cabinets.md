# List Barreau de Nantes law firms

Automatically list Barreau de Nantes law firms on barreaunantes.fr. Get the names of all the law firms in the Barreau de Nantes online directory, with the count.

- Site: barreaunantes.fr
- Address: `reduck/barreaunantes.fr/list_cabinets`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to build a list of law firms in Nantes. You get the firm names. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barreaunantes.fr/list_cabinets`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barreaunantes.fr/list_cabinets
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `cabinets` (array, required)

## FAQ

### What does "List Barreau de Nantes law firms" do?

All law firms (cabinets) listed in the Barreau de Nantes online directory, as their names, with the count.

### How do I automatically list Barreau de Nantes law firms on barreaunantes.fr?

Ask an AI agent connected to Reduck to run reduck/barreaunantes.fr/list_cabinets, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barreaunantes.fr/list_cabinets

### Is there a barreaunantes.fr API to list Barreau de Nantes law firms?

You do not need one. "List Barreau de Nantes law firms" drives the real barreaunantes.fr pages in a browser, so it works whether or not barreaunantes.fr offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, cabinets.

### Do I need to be logged in to barreaunantes.fr?

No. It only uses pages of barreaunantes.fr that are reachable without signing in.

### Does it change anything on barreaunantes.fr, or only read data?

It only reads. It looks things up on barreaunantes.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barreaunantes.fr/list_cabinets, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barreaunantes.fr/list_cabinets

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barreaunantes.fr/list_cabinets
