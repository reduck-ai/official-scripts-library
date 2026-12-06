# Set the Facebook account language

Automatically set the Facebook account language on facebook.com. Change the interface language of your Facebook account.

- Site: facebook.com
- Address: `reduck/facebook.com/set_facebook_language`
- Updated: 2026-12-01 (v1)
- Author: Reduck AI (reduck)

## About

Give the language by its name as Facebook lists it, for example English (US) or Français (France). You get the language before and after the change. If the name does not exist, the run fails and gives the list of available names. The change applies to the whole account, also to emails and notifications. It needs a browser signed in to Facebook.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/facebook.com/set_facebook_language`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/facebook.com/set_facebook_language
```

## Input

- `language` (string, required): Native name of the language as Facebook lists it, e.g. English (US), Français (France), Español.

## Output

- `changed` (boolean, required)
- `current` (string, required)
- `previous` (string | null, required)

## FAQ

### What does "Set the Facebook account language" do?

Change the interface language of the signed-in Facebook account, picking it by its native name exactly as Facebook lists it (for example English (US) or Français (France)). Returns the language that was selected before and the one selected now, and fails with the list of available names when the requested one does not exist. The change applies to the whole account, including emails and notifications, until it is changed again.

### How do I automatically set the Facebook account language on facebook.com?

Ask an AI agent connected to Reduck to run reduck/facebook.com/set_facebook_language, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/set_facebook_language

### Is there a facebook.com API to set the Facebook account language?

You do not need one. "Set the Facebook account language" drives the real facebook.com pages in a browser, so it works whether or not facebook.com offers an API for this.

### What information do I need to provide?

Required: language.

### What does it return?

It returns changed, current, previous.

### Do I need to be logged in to facebook.com?

Yes. It acts as you on facebook.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for facebook.com.

### Does it change anything on facebook.com, or only read data?

It makes changes on facebook.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/facebook.com/set_facebook_language, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/set_facebook_language

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/facebook.com/set_facebook_language
