# Outlook MCP Server

Outlook MCP Server is a Windows-only Model Context Protocol (MCP) server for Microsoft Outlook Desktop. It connects to the Outlook profile that is already signed in on your machine and exposes mailbox search tools to MCP clients such as OpenCode.

This project is a good fit when you:

- use classic Microsoft Outlook Desktop on Windows
- want local mailbox access through your current Outlook profile
- need to search personal and shared mailboxes from an MCP client
- prefer a local integration instead of building a Microsoft Graph app first

## What It Does

- Connects to a running Outlook Desktop instance through `pywin32`
- Checks access to your personal mailbox and an optional shared mailbox
- Searches for an exact phrase in email subject and body
- Returns full email chains for downstream analysis in an MCP client
- Supports configurable limits for result count and body size

## Requirements

- Windows 10 or Windows 11
- Classic Microsoft Outlook Desktop installed and signed in
- Python 3.8+
- Outlook profile already configured for the mailbox you want to access

## Quick Start

1. Clone the repository:

```powershell
git clone https://github.com/<your-account>/Outlook-MCP-Server.git
cd Outlook-MCP-Server
```

2. Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

3. Review and update [`src/config/config.properties`](src/config/config.properties):

```properties
shared_mailbox_email=team-mailbox@yourcompany.com
shared_mailbox_name=Team Mailbox
max_search_results=50
max_body_chars=0
search_all_folders=false
```

4. Start classic Outlook Desktop and wait until the mailbox is fully loaded.

5. Run the connection test:

```powershell
python tests/test_connection.py
```

6. Start the MCP server:

```powershell
python outlook_mcp.py
```

## Tools Exposed by the Server

### `check_mailbox_access`

Verifies that Outlook is reachable and checks access to the personal mailbox and optional shared mailbox.

### `get_email_chain`

Searches emails by exact phrase across subject and body and returns grouped message chains.

Parameters:

- `search_text` (required)
- `include_personal` (optional, default `true`)
- `include_shared` (optional, default `true`)

## OpenCode Setup

Example `opencode.json` MCP entry using `uv`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "outlook_local": {
      "type": "local",
      "command": [
        "uv",
        "run",
        "--with",
        "mcp>=1.0.0",
        "--with",
        "pywin32>=306",
        "python",
        "D:\\tools\\Outlook-MCP-Server\\outlook_mcp.py"
      ],
      "enabled": true
    }
  }
}
```

This is usually the simplest option on Windows if you already use `uv`, because OpenCode can start the MCP server directly without you manually creating a virtual environment first.

If you prefer a traditional Python environment, point `command` to that Python executable instead:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "outlook_local": {
      "type": "local",
      "command": [
        "D:\\tools\\Outlook-MCP-Server\\.venv\\Scripts\\python.exe",
        "D:\\tools\\Outlook-MCP-Server\\outlook_mcp.py"
      ],
      "enabled": true
    }
  }
}
```

## Configuration Notes

The server loads settings from [`src/config/config.properties`](src/config/config.properties).

Important keys:

- `shared_mailbox_email`: optional shared mailbox SMTP address
- `shared_mailbox_name`: label used in responses
- `max_search_results`: total maximum number of emails returned
- `max_body_chars`: truncate final body output when needed
- `search_all_folders`: include folders beyond Inbox when enabled
- `use_extended_mapi_login`: tries a login path that may reduce prompts in some environments

## Recommended Workflow for Corporate Windows Machines

1. Open Outlook Desktop manually first.
2. Confirm the mailbox is synchronized.
3. Let OpenCode start the server from your MCP config.
4. In OpenCode, list MCP servers and verify the server is online.
5. Run `check_mailbox_access` before your first real search.

## Troubleshooting

### Outlook does not connect

- Make sure you are using classic Outlook Desktop, not the new Outlook app.
- Start Outlook once manually before running the server.
- Verify the same Windows user can open the mailbox in Outlook.

### Security prompt appears

- This can happen when Outlook exposes mailbox data through COM.
- Accept the prompt if your company policy allows it.
- Keep Outlook open while using the MCP server.

### Shared mailbox is missing

- Confirm the mailbox is already visible in Outlook Desktop.
- Check `shared_mailbox_email` for typos.
- Verify you have mailbox permission in Outlook itself.

### Searches are slow or empty

- Try a more specific phrase.
- Lower `max_search_results`.
- Wait until Outlook finishes syncing and indexing.
- Enable `search_all_folders` only when you really need broader coverage.

## Project Layout

```text
Outlook-MCP-Server/
|- outlook_mcp.py
|- requirements.txt
|- src/
|  |- config/
|  |  |- config.properties
|  |  `- config_reader.py
|  `- utils/
|     |- email_formatter.py
|     `- outlook_client.py
`- tests/
   `- test_connection.py
```

## Additional Documentation

- [OpenCode usage guide (Chinese)](docs/OPENCODE_SETUP_zh-CN.md)
- [Configuration reference (Chinese)](docs/CONFIG_REFERENCE_zh-CN.md)
- [Sample `opencode.json`](docs/examples/opencode.json)

## License

MIT License.
