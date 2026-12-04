# Delete OAuth client

Automatically delete OAuth client on console.cloud.google.com. Delete an OAuth client from the Google Cloud Console, by its client id.

- Site: console.cloud.google.com
- Address: `reduck/console.cloud.google.com/delete_oauth_client`
- Updated: 2026-12-01 (v6)
- Author: Reduck AI (reduck)

## About

Use it to remove an OAuth client that you no longer use. It deletes the client as you, at once. You can restore it for 30 days from the console. It needs a browser signed in to the Google Cloud Console.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/console.cloud.google.com/delete_oauth_client`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/console.cloud.google.com/delete_oauth_client
```

## Input

- `clientId` (string, required): Full OAuth client id, e.g. 123456789012-abc123.apps.googleusercontent.com — as returned by create_oauth_client or shown on the client's own console page
- `projectId` (string, required): GCP project id that owns the OAuth client, e.g. my-project-123456

## Output

- `clientId` (string, required)

## FAQ

### What does "Delete OAuth client" do?

Delete an OAuth 2.0 client from the Google Cloud Console (Google Auth Platform) by its client id. Requires being signed in to the Google Cloud Console. Deletion is immediate, but the client can be restored for 30 days from the console's "Restore deleted OAuth clients" page.

### How do I automatically delete OAuth client on console.cloud.google.com?

Ask an AI agent connected to Reduck to run reduck/console.cloud.google.com/delete_oauth_client, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/console.cloud.google.com/delete_oauth_client

### Is there a console.cloud.google.com API to delete OAuth client?

You do not need one. "Delete OAuth client" drives the real console.cloud.google.com pages in a browser, so it works whether or not console.cloud.google.com offers an API for this.

### What information do I need to provide?

Required: projectId, clientId.

### What does it return?

It returns clientId.

### Do I need to be logged in to console.cloud.google.com?

Yes. It acts as you on console.cloud.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for console.cloud.google.com.

### Does it change anything on console.cloud.google.com, or only read data?

It makes changes on console.cloud.google.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/console.cloud.google.com/delete_oauth_client, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/console.cloud.google.com/delete_oauth_client

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/console.cloud.google.com/delete_oauth_client
