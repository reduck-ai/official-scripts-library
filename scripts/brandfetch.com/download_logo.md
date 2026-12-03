# Download Brandfetch brand logo pack

Automatically download Brandfetch brand logo pack on brandfetch.com. Download the full Brandfetch logo pack of a company as a zip file, from its domain.

- Site: brandfetch.com
- Address: `reduck/brandfetch.com/download_logo`
- Updated: 2026-12-01 (v9)
- Author: Reduck AI (reduck)

## About

Use it to get a company's logos, icons and banners for a slide, a page or a document. Files come as SVG, PNG or WebP, with the brand name. If Brandfetch has no page for the domain, the answer says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brandfetch.com/download_logo`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brandfetch.com/download_logo
```

## Input

- `domain` (string, required): Company domain, e.g. "apple.com", "canva.com", "spotify.com"

## Output

- `brand` (string | null, required): Clean display name of the brand, e.g. "Apple"; null when found is false
- `found` (boolean, required): false if Brandfetch has no page for this domain
- `domain` (string, required)
- `filename` (string | null, required): Suggested filename of the downloaded zip; null when found is false
- `url` (string | null, optional): Link to the zip's bytes when they are not on the browser's machine (managed browser); null otherwise
- `path` (string | null, optional): Path of the downloaded zip on the machine running the browser (extension device); null on a managed browser or when found is false

## FAQ

### What does "Download Brandfetch brand logo pack" do?

Given a company domain, download its full Brandfetch logo pack (logos, icons and banners as SVG/PNG/WebP) as a zip. Returns the brand name and the file; found is false when Brandfetch has no page for the domain.

### How do I automatically download Brandfetch brand logo pack on brandfetch.com?

Ask an AI agent connected to Reduck to run reduck/brandfetch.com/download_logo, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brandfetch.com/download_logo

### Is there a brandfetch.com API to download Brandfetch brand logo pack?

You do not need one. "Download Brandfetch brand logo pack" drives the real brandfetch.com pages in a browser, so it works whether or not brandfetch.com offers an API for this.

### What information do I need to provide?

Required: domain.

### What does it return?

It returns url, path, brand, found, domain, filename.

### Do I need to be logged in to brandfetch.com?

No. It only uses pages of brandfetch.com that are reachable without signing in.

### Does it change anything on brandfetch.com, or only read data?

It makes changes on brandfetch.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brandfetch.com/download_logo, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brandfetch.com/download_logo

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brandfetch.com/download_logo
