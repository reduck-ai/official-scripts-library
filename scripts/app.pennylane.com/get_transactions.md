# Read Pennylane bank transactions by id

Automatically read Pennylane bank transactions by id on app.pennylane.com. Read Pennylane bank transactions by id: date, label, amount, status, supplier and the card used.

- Site: app.pennylane.com
- Address: `reduck/app.pennylane.com/get_transactions`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to know who paid with which company card. Ids come from the find_transactions_for_invoice script. For a card payment, you get the card and the name of its holder. An id the company does not have comes back as not found. It needs a browser signed in to Pennylane.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.pennylane.com/get_transactions`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/get_transactions
```

## Input

- `companyId` (string | integer, required): The number in the app URL at /companies/<id>/.
- `transactionIds` (array, required): Bank transaction ids, as app.pennylane.com/find_transactions_for_invoice returns them.

## Output

- `transactions` (array, required)

## FAQ

### What does "Read Pennylane bank transactions by id" do?

Reads one or more Pennylane bank transactions by id, as the transaction's detail shows them: date, bank label, amount, account and bank, status, the part still to match, the supplier, and for a card payment the card used and the name of its holder. Use it to know who paid with which company card. Ids come from app.pennylane.com/find_transactions_for_invoice. An id the company does not have comes back with found false. Fails when signed out of Pennylane.

### How do I automatically read Pennylane bank transactions by id on app.pennylane.com?

Ask an AI agent connected to Reduck to run reduck/app.pennylane.com/get_transactions, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/get_transactions

### Is there a app.pennylane.com API to read Pennylane bank transactions by id?

You do not need one. "Read Pennylane bank transactions by id" drives the real app.pennylane.com pages in a browser, so it works whether or not app.pennylane.com offers an API for this.

### What information do I need to provide?

Required: companyId, transactionIds.

### What does it return?

It returns transactions.

### Do I need to be logged in to app.pennylane.com?

Yes. It acts as you on app.pennylane.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for app.pennylane.com.

### Does it change anything on app.pennylane.com, or only read data?

It only reads. It looks things up on app.pennylane.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.pennylane.com/get_transactions, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.pennylane.com/get_transactions

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.pennylane.com/get_transactions
