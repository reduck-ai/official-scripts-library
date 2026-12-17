# Supabase whoami (signed-in account)

Check which Supabase account this browser is signed in to, by its email.

- Site: supabase.com
- Address: `reduck/supabase.com/whoami`
- Updated: 2026-11-30 (v3)
- Author: Reduck AI (reduck)

## About

A quick check to run before other Supabase scripts. If the browser is signed out, you get a normal answer that says so, not an error. It reads nothing else from the account.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/supabase.com/whoami`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/supabase.com/whoami
```

## Input

It takes no input.

## Output

- `evidence` (string, required)
- `loggedIn` (boolean, required)
- `email` (string | null, optional)

## FAQ

### What does "Supabase whoami (signed-in account)" do?

Report which Supabase dashboard account this browser is signed in as: the account email. Being signed out is reported as a normal answer (loggedIn false), not an error, so it can be used to check a session before running other Supabase scripts.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns email, evidence, loggedIn.

### Do I need to be logged in to supabase.com?

Yes. It acts as you on supabase.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for supabase.com.

### Does it change anything on supabase.com, or only read data?

It only reads. It looks things up on supabase.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/supabase.com/whoami, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/supabase.com/whoami

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/supabase.com/whoami
