# Create a HubSpot deal

Automatically create a HubSpot deal on app.hubspot.com. Create a deal in HubSpot, with optional amount, pipeline, stage, close date and owner, and get its id and link.

- Site: app.hubspot.com
- Address: `reduck/app.hubspot.com/create_deal`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Use it to log a new sales opportunity from a chat or a workflow. Pipeline and stage can be given by name. Without them, the deal goes to the first stage of the default pipeline. Unknown values are refused, with the list of valid ones. It creates the deal as you. It needs a browser signed in to HubSpot.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/app.hubspot.com/create_deal`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/app.hubspot.com/create_deal
```

## Input

- `name` (string, required): The deal name.
- `stage` (string, optional): Stage id or name in that pipeline; its first stage when left out.
- `amount` (number, optional)
- `ownerId` (string, optional): Owner id, as list_deals returns it in ownerId.
- `dealType` (string, optional)
- `pipeline` (string, optional): Pipeline id or name; the default pipeline when left out.
- `portalId` (string, optional): The HubSpot account id, when the login has more than one.
- `priority` (string, optional)
- `closeDate` (string, optional): Expected close date, e.g. 2026-12-31.
- `description` (string, optional)

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `owner` (string | null, optional)
- `stage` (string | null, optional)
- `amount` (number | null, optional)
- `ownerId` (string | null, optional)
- `stageId` (string | null, optional)
- `currency` (string | null, optional)
- `dealType` (string | null, optional)
- `isClosed` (boolean | null, optional)
- `pipeline` (string | null, optional)
- `priority` (string | null, optional)
- `closeDate` (string | null, optional)
- `createdAt` (string | null, optional)
- `updatedAt` (string | null, optional)
- `pipelineId` (string | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Create a HubSpot deal" do?

Create a deal in a HubSpot account with a name, and optionally an amount, pipeline, stage, close date, owner, deal type, priority and description. Pipeline and stage are matched by id or by the name the account shows; without them the deal goes to the first stage of the default pipeline. Unknown values are refused with the valid ones. The deal is read back from HubSpot and returned with its id and link. Finds the account and its region automatically; pass portalId when the login has several accounts.

### How do I automatically create a HubSpot deal on app.hubspot.com?

Ask an AI agent connected to Reduck to run reduck/app.hubspot.com/create_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.hubspot.com/create_deal

### Is there a app.hubspot.com API to create a HubSpot deal?

You do not need one. "Create a HubSpot deal" drives the real app.hubspot.com pages in a browser, so it works whether or not app.hubspot.com offers an API for this.

### What information do I need to provide?

Required: name. Optional: stage, amount, ownerId, dealType, pipeline, portalId, priority, closeDate, description.

### What does it return?

It returns id, url, name, owner, stage, amount, ownerId, stageId, currency, dealType, isClosed, pipeline, priority, closeDate, createdAt, updatedAt, pipelineId, description.

### Do I need to be logged in to app.hubspot.com?

Yes. It acts as you on app.hubspot.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for app.hubspot.com.

### Does it change anything on app.hubspot.com, or only read data?

It makes changes on app.hubspot.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/app.hubspot.com/create_deal, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/app.hubspot.com/create_deal

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/app.hubspot.com/create_deal
