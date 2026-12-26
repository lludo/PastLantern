# PastLantern — Genealogy

[PastLantern — Genealogy](https://pastlantern.com/) is a native genealogy and family tree app for Mac. Your tree, records, photos, DNA matches and family stories live together in one library on your Mac. PastLantern finds the faces, checks the tree and shows what to look for next. Then, if you like, you can connect your own AI assistant.

This repository holds the **public documentation** for PastLantern and **ready-to-copy configuration examples** for its built-in MCP server and command-line tool. It contains no application source code. The MCP server and the command-line tool are part of the PastLantern app; there is nothing to install from this repository.

## Download

- **Download PastLantern for Mac:** <https://pastlantern.com/help/#download> (direct: <https://pastlantern.com/download/PastLantern.zip>)
- The download currently arrives as a file and app named `Genealogy`. That is PastLantern.
- No account needed.

### Releases

[PastLantern 1.0.2 for Mac](https://github.com/lludo/PastLantern/releases/tag/1.0.2) (build 46) adds a year-by-year Timeline, Quick Notes and guided research. The Documents tab is now called Artifacts. Read the [release notes](https://pastlantern.com/releases/) or browse [all Mac releases](https://github.com/lludo/PastLantern/releases).

**Before updating from 1.0.0 or 1.0.1**, back up your library with your current version. Use a volume that supports exclusive directory creation, such as an APFS volume, for backup and restore. PastLantern refuses exFAT destinations. Update every Mac that uses the library before reopening it. PastLantern can reopen your library at launch. The first time the app or `genealogyctl` opens it for writing, it upgrades the library in place. Earlier versions cannot open the upgraded library.

## Requirements and pricing

- macOS 26 or later on a Mac with Apple silicon.
- Interface in English, French and Simplified Chinese.
- Free for trees of up to 20 people. Larger libraries can be tried in short sessions.
- A one-time licence (US$20) removes the limit. No subscription. See [pricing](https://pastlantern.com/buy/).

## Key features

- Import a GEDCOM family tree and keep records, scans and photos side by side.
- Five ways to see your tree: close family, relatives, ancestors, descendants and an ancestor wheel.
- Faces found in photos for you to name.
- Records shown beside their transcription or translation.
- More than 40 automatic checks, such as a death before a birth or a likely duplicate.
- Open questions, research gaps and conflicts, to show what to look for next.
- Suggestions wait for your review, and History tracks changes, with Undo for most edits (imports cannot be undone).
- Optional: connect your own AI assistant through MCP, or an AI agent through the command line.

## MCP server

PastLantern has its own MCP (Model Context Protocol) server, so assistants such as Claude and Cursor that run on your Mac can read the family records you choose, look for what is missing, draw charts and suggest changes. An assistant connected through MCP cannot change your library directly: its suggestions wait in Research → Review, where you accept, edit or reject them.

Quick start:

1. In PastLantern, open **Settings → Assistants** and choose **Add Assistant…**
2. Choose what the assistant may read, then confirm with Touch ID or your Mac password.
3. Copy the configuration PastLantern shows you (your library path and token are filled in) into your assistant. Examples: [`examples/claude_desktop_config.json`](examples/claude_desktop_config.json) and [`examples/cursor_mcp.json`](examples/cursor_mcp.json).
4. Restart the assistant and ask: *“What’s in my family library?”*

Full guide: [docs/mcp.md](docs/mcp.md) · <https://pastlantern.com/mcp/>

## Command-line tool

`genealogyctl` is PastLantern’s command-line tool (CLI). Use it in Terminal, in a script, or let an AI agent such as Claude Code or Codex use it. It can do nearly everything the app does with your library: search, draw charts, add people and photos, import and export a tree, undo and back up.

Full guide: [docs/cli.md](docs/cli.md) · <https://pastlantern.com/cli/>

## Privacy

- Your library lives on your Mac, and no account is needed.
- PastLantern works without an AI assistant. If you connect an assistant through MCP, you choose what it may read. An AI agent using the command-line tool (`genealogyctl`) can read your whole library and make most changes directly. In both cases, its provider may receive what it reads.
- Privacy policy: <https://pastlantern.com/privacy/>

## Guides and documentation

Guides on the PastLantern website:

- [Family history guides](https://pastlantern.com/guides/): all the guides in one place.
  - [Import a GEDCOM family tree on Mac](https://pastlantern.com/guides/import-gedcom/)
  - [Organize and identify old family photos](https://pastlantern.com/guides/old-family-photos/)
  - [Transcribe handwritten family records](https://pastlantern.com/guides/handwritten-records/)
- [Help and FAQ](https://pastlantern.com/help/): download, getting started, backups, updates and connecting an AI assistant.
- [Prompts for Claude, Codex and your family tree](https://pastlantern.com/ai/): what to type, how to check the answer, and how assistants and command-line agents differ on approvals and privacy.
- [Pricing and refunds](https://pastlantern.com/buy/)
- [Press kit](https://pastlantern.com/press/): logo, app icon and screenshots.

MCP and command-line guides:

- [MCP server guide](docs/mcp.md), also on the website: <https://pastlantern.com/mcp/> (also in [Français](https://pastlantern.com/fr/mcp/) and [简体中文](https://pastlantern.com/zh/mcp/))
- [Command-line tool guide](docs/cli.md), also on the website: <https://pastlantern.com/cli/>
- Website home page: <https://pastlantern.com/>

## Issues and feedback

Report a problem with this documentation or an example on the [Issues](https://github.com/lludo/PastLantern/issues) page. For help with the app, see [pastlantern.com/help](https://pastlantern.com/help/). Please never post your assistant token or private family details.

## License

The documentation and example configuration files in this repository are licensed under the [MIT License](LICENSE). The PastLantern macOS application and any app binaries attached to GitHub Releases are proprietary software governed by its [terms of use](https://pastlantern.com/terms/) and are not covered by the MIT License.

Made by Ludovic Landry · [@PastLantern on X](https://x.com/PastLantern)
