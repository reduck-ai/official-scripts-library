# Create Google Drive folder

Automatically create Google Drive folder on drive.google.com. Create a folder in Google Drive and get its id and name.

- Site: drive.google.com
- Address: `reduck/drive.google.com/create_folder`
- Updated: 2026-12-01 (v6)
- Author: Reduck AI (reduck)

## About

Use it to prepare a place for files before you upload or move them. You can put the folder inside a parent folder. It creates the folder as you. It needs a browser signed in to Google.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/drive.google.com/create_folder`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/drive.google.com/create_folder
```

## Input

- `name` (string, required): Name for the new folder
- `parentId` (string, optional): Optional: the <id> in drive.google.com/drive/folders/<id> to create the folder inside. Omitted = created at the root of My Drive.

## Output

- `name` (string, required)
- `folderId` (string, required)
- `parentId` (string | null, optional): The folder the new folder was actually created in, read back from the listing it appeared in. Drive's own id for My Drive is returned when no parentId was given.

## FAQ

### What does "Create Google Drive folder" do?

Create a new folder in Google Drive, optionally inside a given parent folder. Returns the new folder's id and name.

### How do I automatically create Google Drive folder on drive.google.com?

Ask an AI agent connected to Reduck to run reduck/drive.google.com/create_folder, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/drive.google.com/create_folder

### Is there a drive.google.com API to create Google Drive folder?

You do not need one. "Create Google Drive folder" drives the real drive.google.com pages in a browser, so it works whether or not drive.google.com offers an API for this.

### What information do I need to provide?

Required: name. Optional: parentId.

### What does it return?

It returns name, folderId, parentId.

### Do I need to be logged in to drive.google.com?

Yes. It acts as you on drive.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for drive.google.com.

### Does it change anything on drive.google.com, or only read data?

It makes changes on drive.google.com, like sending, posting, booking or buying something.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/drive.google.com/create_folder, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/drive.google.com/create_folder

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/drive.google.com/create_folder
