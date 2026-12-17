# Get Microsoft Teams chat messages

Automatically get Microsoft Teams chat messages on teams.microsoft.com. Read the messages of a one-to-one Microsoft Teams chat, by the contact's name.

- Site: teams.microsoft.com
- Address: `reduck/teams.microsoft.com/get_chat_messages`
- Updated: 2026-12-01 (v12)
- Author: Reduck AI (reduck)

## About

Use it to summarize or search a conversation. It finds the person, opens the chat and returns each loaded message with its sender, time and text. It does not need admin or export rights. It needs a browser signed in to Microsoft Teams.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/teams.microsoft.com/get_chat_messages`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/teams.microsoft.com/get_chat_messages
```

## Input

- `contactName` (string, required): Display name of the person whose 1:1 chat to open, as it appears in Teams (e.g. "April Deere").

## Output

- `messages` (array, required)
- `contactName` (string, required)

## FAQ

### What does "Get Microsoft Teams chat messages" do?

Read messages from a 1:1 Teams chat by contact name. Finds the person, opens their chat, and returns every currently-loaded message with sender, ISO timestamp and text. Needs no admin or export permission.

### How do I automatically get Microsoft Teams chat messages on teams.microsoft.com?

Ask an AI agent connected to Reduck to run reduck/teams.microsoft.com/get_chat_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/teams.microsoft.com/get_chat_messages

### Is there a teams.microsoft.com API to get Microsoft Teams chat messages?

You do not need one. "Get Microsoft Teams chat messages" drives the real teams.microsoft.com pages in a browser, so it works whether or not teams.microsoft.com offers an API for this.

### What information do I need to provide?

Required: contactName.

### What does it return?

It returns messages, contactName.

### Do I need to be logged in to teams.microsoft.com?

Yes. It acts as you on teams.microsoft.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for teams.microsoft.com.

### Does it change anything on teams.microsoft.com, or only read data?

It only reads. It looks things up on teams.microsoft.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/teams.microsoft.com/get_chat_messages, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/teams.microsoft.com/get_chat_messages

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/teams.microsoft.com/get_chat_messages
