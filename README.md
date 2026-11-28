<p align="center">
  <img src="icon.png" width="96" height="96" alt="Spotify MCP Server">
</p>

<h1 align="center">Spotify MCP Server</h1>

<p align="center">
  Control Spotify playback, search, queue, and playlists from Claude Desktop and Claude Code.<br>
  Built with <a href="https://github.com/modelcontextprotocol/python-sdk">FastMCP</a> (MCP SDK v1.26+).
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/overview-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/overview-light.svg">
  <img alt="Spotify MCP Server connecting Claude Code slash commands and Claude Desktop to Spotify via FastMCP" src="./assets/overview-light.svg" width="100%">
</picture>

> **Note:** Playback controls (play, pause, skip, volume) require Spotify Premium. Search and playlist tools work on free accounts.

## Install options

| Method | Best for | Setup |
| --- | --- | --- |
| `.mcpb` desktop extension | Claude Desktop | Download from Releases, double-click, enter credentials |
| Claude Code plugin | Claude Code | `claude plugin marketplace add` + `install`, adds `/spotify:*` commands |
| Manual JSON config | Custom MCP setups | Point `claude_desktop_config.json` at `uv run ... server.py` |

## Prerequisites

Create a Spotify app once to get API credentials:

1. Open [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard) and click **Create App**.
2. Set the Redirect URI to `http://127.0.0.1:8080/callback`.
3. Copy your **Client ID** and **Client Secret**.

Requires Python 3.10+ and [uv](https://docs.astral.sh/uv/).

## Install

### Claude Desktop

**One-click `.mcpb` install (recommended):**

1. Download [`spotify-mcp-server-0.2.2.mcpb`](https://github.com/maloqab/spotify-mcp-server/releases/latest) from the latest release.
2. Double-click the file and enter your Spotify Client ID and Client Secret when prompted.

**Manual config:**

Add this entry to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "spotify": {
      "command": "uv",
      "args": ["run", "--directory", "/absolute/path/to/spotify-mcp-server", "python", "server.py"],
      "env": {
        "SPOTIFY_CLIENT_ID": "your_id",
        "SPOTIFY_CLIENT_SECRET": "your_secret",
        "SPOTIFY_REDIRECT_URI": "http://127.0.0.1:8080/callback"
      }
    }
  }
}
```

### Claude Code

Install the plugin to enable `/spotify:*` slash commands:

```bash
claude plugin marketplace add maloqab/spotify-mcp-server
claude plugin install spotify
```

Export your credentials (add these to your shell profile to persist them):

```bash
export SPOTIFY_CLIENT_ID="your_id"
export SPOTIFY_CLIENT_SECRET="your_secret"
export SPOTIFY_REDIRECT_URI="http://127.0.0.1:8080/callback"
export SPOTIFY_MCP_DIR="/path/to/spotify-mcp-server"
```

Run once to install dependencies and authorize with Spotify:

```bash
cd "$SPOTIFY_MCP_DIR" && uv sync
uv run python -c "from server import get_spotify; get_spotify(); print('Done')"
```

Available slash commands:

```text
/spotify:now-playing          # current track
/spotify:play Yesterday       # play a song
/spotify:pause                # pause playback
/spotify:skip                 # next track
/spotify:previous             # previous track
/spotify:search Drake         # search catalog
/spotify:queue                # view queue
/spotify:playlists            # list playlists
/spotify:volume 75            # set volume
/spotify:recently-played      # recent history
```

## Tools (16)

| Category | Tools |
| --- | --- |
| Playback | current track, play, pause, skip, previous, volume |
| Search | tracks, albums, artists, playlists |
| Queue | view queue, add tracks |
| Playlists | list, view tracks, create, add/remove tracks |
| Info | track details, recently played |

## Why build another Spotify MCP server

Older Spotify MCP servers pin outdated MCP SDK versions and often fail to surface tools in Claude Code even when connected ([anthropics/claude-code#12164](https://github.com/anthropics/claude-code/issues/12164)), require hand-editing JSON for Claude Desktop, and expose no slash commands. This server is written directly on FastMCP (MCP SDK v1.26+) and ships as a `.mcpb` bundle, a Claude Code plugin, and a standard stdio MCP server.

## License

[MIT](LICENSE)
