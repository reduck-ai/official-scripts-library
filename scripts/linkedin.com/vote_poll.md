# vote_poll

Vote in a LinkedIn poll and get the results after your vote.

- Site: linkedin.com
- Address: `reduck/linkedin.com/vote_poll`
- Updated: 2026-12-01 (v21)
- Author: Reduck AI (reduck)

## About

Give it the poll post's link and the text of the option. It votes as you and returns the options, your choice and the vote counts. The poll's author can see your vote. You cannot change or remove a vote on LinkedIn. It needs a browser signed in to LinkedIn.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/linkedin.com/vote_poll`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/linkedin.com/vote_poll
```

## Input

- `option` (string, required): The exact text of the option to vote for, matched against the poll's own option list.
- `postUrl` (string, required): The poll post's permalink, e.g. from linkedin.com/search_posts or linkedin.com/get_post.

## Output

- `voted` (boolean, required)
- `options` (array, required)
- `already_voted` (boolean, required): True when the account had already voted in this poll before this call - LinkedIn does not allow changing a vote through this flow (an Undo affordance exists separately, out of scope).
- `selectedOption` (string | null, optional)

## FAQ

### What does "vote_poll" do?

Vote in a LinkedIn poll post by its permalink and the option text to select. Your vote is visible to the poll's author and, depending on the poll's settings, to other voters. Returns the options as the poll lists them, which one was selected, and the vote counts/percentages after voting. Voting is permanent — LinkedIn gives no way to change or retract a poll vote once cast.

### What information do I need to provide?

Required: postUrl, option.

### What does it return?

It returns voted, options, already_voted, selectedOption.

### Do I need to be logged in to linkedin.com?

Yes. It acts as you on linkedin.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for linkedin.com.

### Does it change anything on linkedin.com, or only read data?

It makes changes on linkedin.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/linkedin.com/vote_poll, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/linkedin.com/vote_poll

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/linkedin.com/vote_poll
