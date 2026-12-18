# Get TikTok sound/music videos

Automatically get TikTok sound/music videos on tiktok.com. List the TikTok videos that use one sound, by its music id.

- Site: tiktok.com
- Address: `reduck/tiktok.com/get_music_videos`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to see how a sound is used and how far it spreads. You choose how many videos to get. It needs a browser signed in to TikTok.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tiktok.com/get_music_videos`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tiktok.com/get_music_videos
```

## Input

- `musicId` (string, required): Numeric TikTok sound/music id (the `music.id` returned by get_video / get_user_videos), or a sound URL containing it.
- `count` (integer, optional): Target number of videos to collect; scrolls the sound feed until this many are gathered or results run out.

## Output

- `videos` (array, required)
- `hasMore` (boolean, required)
- `musicId` (string, required)
- `title` (string | null, optional): Sound title, if present on the returned items.

## FAQ

### What does "Get TikTok sound/music videos" do?

List videos that use a given TikTok sound, by music id, up to `count`.

### How do I automatically get TikTok sound/music videos on tiktok.com?

Ask an AI agent connected to Reduck to run reduck/tiktok.com/get_music_videos, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tiktok.com/get_music_videos

### Is there a tiktok.com API to get TikTok sound/music videos?

You do not need one. "Get TikTok sound/music videos" drives the real tiktok.com pages in a browser, so it works whether or not tiktok.com offers an API for this.

### What information do I need to provide?

Required: musicId. Optional: count.

### What does it return?

It returns title, videos, hasMore, musicId.

### Do I need to be logged in to tiktok.com?

Yes. It acts as you on tiktok.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for tiktok.com.

### Does it change anything on tiktok.com, or only read data?

It only reads. It looks things up on tiktok.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tiktok.com/get_music_videos, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tiktok.com/get_music_videos

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tiktok.com/get_music_videos
