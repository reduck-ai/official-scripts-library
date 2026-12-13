# Pulley — list my tasks

Automatically list my tasks on pulley.com. List your pending Pulley tasks across all your companies, such as documents to sign or grants to accept.

- Site: pulley.com
- Address: `reduck/pulley.com/list_tasks`
- Updated: 2026-12-01 (v2)
- Author: Reduck AI (reduck)

## About

Use it to see what equity actions wait for you. For each task you get the type, name, company, date, document type, shares, security class and equity plan. It reads only and changes nothing. It needs a browser signed in to Pulley.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/pulley.com/list_tasks`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/pulley.com/list_tasks
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `tasks` (array, required)

## FAQ

### What does "Pulley — list my tasks" do?

List the signed-in Pulley user's pending tasks across all companies (e.g. sign a document, accept a grant, exercise options): each task's type, object id, name, company, date, document type, shares, security class and equity plan. Read-only; signed out is a clear error. A user with nothing pending returns an empty list — only that case has been observed so far.

### How do I automatically list my tasks on pulley.com?

Ask an AI agent connected to Reduck to run reduck/pulley.com/list_tasks, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pulley.com/list_tasks

### Is there a pulley.com API to list my tasks?

You do not need one. "Pulley — list my tasks" drives the real pulley.com pages in a browser, so it works whether or not pulley.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, tasks.

### Do I need to be logged in to pulley.com?

Yes. It acts as you on pulley.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for pulley.com.

### Does it change anything on pulley.com, or only read data?

It only reads. It looks things up on pulley.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/pulley.com/list_tasks, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/pulley.com/list_tasks

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/pulley.com/list_tasks
