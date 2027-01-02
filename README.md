<h1 align="center">
  <a href="https://pastlantern.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <img src="assets/logo-light.png" alt="PastLantern — Genealogy" width="320">
    </picture>
  </a>
</h1>

<h3 align="center">Don’t just keep your family history. Discover it.</h3>

<p align="center">
  A native genealogy and family tree app for Mac.<br>
  Your tree, records, photos, DNA matches and family stories, together in one library on your Mac.
</p>

<p align="center">
  <a href="https://pastlantern.com/help/#download"><strong>Download for Mac</strong></a> ·
  <a href="https://pastlantern.com/">Website</a> ·
  <a href="https://pastlantern.com/guides/">Guides</a> ·
  <a href="https://pastlantern.com/releases/">Release notes</a> ·
  <a href="https://pastlantern.com/help/">Help</a>
</p>

<p align="center">
  <a href="https://github.com/lludo/PastLantern/releases/latest"><img src="https://img.shields.io/github/v/release/lludo/PastLantern?label=release&color=3f6b4a" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-26%2B%20%C2%B7%20Apple%20silicon-3f6b4a" alt="macOS 26 or later on Apple silicon">
  <a href="https://pastlantern.com/releases/"><img src="https://img.shields.io/badge/languages-12-3f6b4a" alt="Available in 12 languages"></a>
</p>

<p align="center">
  <a href="https://pastlantern.com/">
<picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/screens/tree-family-dark.webp">
      <img src="assets/screens/tree-family-light.webp" alt="The Family tree view in PastLantern, with a quick look at the selected person">
    </picture>
  </a>
</p>

PastLantern finds the faces, checks the tree and shows what to look for next. Then, if you like, you can connect your own AI assistant.

This repository holds the **public documentation** for PastLantern and **ready-to-copy configuration examples** for its built-in MCP server and command-line tool. It contains no application source code. The MCP server and the command-line tool are part of the PastLantern app; there is nothing to install from this repository. The app itself is proprietary: the [MIT License](LICENSE) covers only these documents and examples.

## A quick tour

<p align="center">
  <a href="assets/tour.mp4"><img src="assets/tour.webp" alt="A short PastLantern tour showing the family tree, the library of records and photos, automatic checks, faces in a painting, a source passage and DNA connections" width="900"></a>
</p>

<p align="center"><sub>The same tour as a <a href="assets/tour.mp4">video</a>.</sub></p>

## What it looks like

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://pastlantern.com/#everything"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/documents-dark.webp">
  <img src="assets/screens/documents-light.webp" alt="The library with photos, records, books and reports in one grid">
</picture></a>
      <p><strong>Every record, every photo, every memory.</strong><br>Scans, photos, books and reports sit in one library, beside the people they are about.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://pastlantern.com/#photos"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/photo-faces-dark.webp">
  <img src="assets/screens/photo-faces-light.webp" alt="Faces found in a group picture, with a name or a maybe for each">
</picture></a>
      <p><strong>Who is that in the back row?</strong><br>PastLantern finds the faces. You name them, or mark one as a maybe until you are sure.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://pastlantern.com/#research"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/research-consistency-dark.webp">
  <img src="assets/screens/research-consistency-light.webp" alt="Consistency checks listing what does not add up in the tree">
</picture></a>
      <p><strong>It notices what doesn’t add up.</strong><br>More than 40 automatic checks read the whole tree. You decide what each finding means.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://pastlantern.com/#research"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/research-questions-dark.webp">
  <img src="assets/screens/research-questions-light.webp" alt="Open research questions grouped by who can answer them">
</picture></a>
      <p><strong>Know who to ask.</strong><br>Open questions are grouped by the relative or archive that can answer them.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://pastlantern.com/#records"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/fact-source-dark.webp">
  <img src="assets/screens/fact-source-light.webp" alt="A fact opened on the exact passage of the record that supports it">
</picture></a>
      <p><strong>Go straight to the passage.</strong><br>Open a fact to see the record, the photo or the person it rests on.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://pastlantern.com/#dna"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/dna-connections-dark.webp">
  <img src="assets/screens/dna-connections-light.webp" alt="The DNA connections map with Achilles selected and his confirmed matches on the right">
</picture></a>
      <p><strong>Which branch do you share?</strong><br>Follow reported DNA matches back to the people in your tree.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://pastlantern.com/#together"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/quick-note-dark.webp">
  <img src="assets/screens/quick-note-light.webp" alt="A Quick Note taken over a picture while a relative talks">
</picture></a>
      <p><strong>Listen now. Sort it out later.</strong><br>Take a Quick Note while a relative talks, with their name on what they told you.</p>
    </td>
    <td width="50%" valign="top">
      <a href="https://pastlantern.com/#ai"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/screens/research-review-dark.webp">
  <img src="assets/screens/research-review-light.webp" alt="A suggestion waiting in Research, Review to be confirmed or rejected">
</picture></a>
      <p><strong>Help that suggests; you decide.</strong><br>A suggestion, from the app or from an assistant you connect, waits for your review.</p>
    </td>
  </tr>
</table>

<p align="center"><sub>The screens show our sample family, the Greek gods. The dates are made up. The pictures are public-domain or openly licensed works held by museums and libraries.</sub></p>

## Download

- **Download PastLantern for Mac:** <https://pastlantern.com/help/#download> (direct: <https://pastlantern.com/download/PastLantern.zip>)
- If the ZIP won’t open, [download the same signed ZIP from GitHub](https://github.com/lludo/PastLantern/releases/latest). Check the file size and SHA-256 on the release page before extracting it.
- The download currently arrives as a file and app named `Genealogy`. That is PastLantern.
- No account needed.

### Releases

[PastLantern 1.2.0 for Mac](https://github.com/lludo/PastLantern/releases/tag/1.2.0) (build 48) lets you bookmark scenes in old films, identify the people you see and hear, and record a relative’s commentary as you watch. Organize records in nested boxes and collections in the Artifacts sidebar. Review your assistant’s suggestions one person at a time and browse a region’s towns beside the map. Read the [release notes](https://pastlantern.com/releases/) or browse [all Mac releases](https://github.com/lludo/PastLantern/releases).

Use PastLantern 1.2.0 or later on every Mac that opens your library. The first time the app or command-line tool opens the library for writing, it upgrades automatically. This can happen at launch. Older versions can’t open the upgraded library.

## Requirements and pricing

- macOS 26 or later on a Mac with Apple silicon.
- Interface in English, French, German, Spanish, Dutch, Swedish, Norwegian Bokmål, Danish, Italian, Brazilian Portuguese, Simplified Chinese and Traditional Chinese.
- Free for trees of up to 20 people. Larger libraries can be tried in short sessions.
- A one-time licence (US$20) removes the limit. No subscription. See [pricing](https://pastlantern.com/buy/).

## Key features

- Import a GEDCOM family tree and keep records, scans and photos side by side.
- Five ways to see your tree: close family, relatives, ancestors, descendants and an ancestor wheel.
- Faces found in photos for you to name.
- Records shown beside their transcription or translation.
- More than 40 automatic checks, such as a death before a birth or a likely duplicate.
- Open questions, research gaps and conflicts, to show what to look for next.
- Suggestions wait for your review, and History tracks changes, with Undo for most edits (a published family-tree import cannot be undone).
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
- Recordings, the log of what you viewed and transcripts stay in your library and its backups. Speech is transcribed on your Mac. If you choose the optional multilingual model in **Settings → On-Device Models**, Hugging Face sees your IP address when you download it.
- PastLantern works without an AI assistant. If you connect an assistant through MCP, you choose what it may read. An AI agent using the command-line tool (`genealogyctl`) can read your whole library and make most changes directly. In both cases, its provider may receive what it reads.
- Privacy policy: <https://pastlantern.com/privacy/>

## Guides and documentation

Guides on the PastLantern website:

- [Family history guides](https://pastlantern.com/guides/): all the guides in one place.
  - [Import a GEDCOM family tree on Mac](https://pastlantern.com/guides/import-gedcom/)
  - [Organize and identify old family photos](https://pastlantern.com/guides/old-family-photos/)
  - [Record a family interview with old photos](https://pastlantern.com/guides/family-interviews/) · [En français](https://pastlantern.com/fr/guides/family-interviews/)
  - [Transcribe handwritten family records](https://pastlantern.com/guides/handwritten-records/)
- [Help and FAQ](https://pastlantern.com/help/): download, getting started, backups, updates and connecting an AI assistant.
- [Prompts for Claude, Codex and your family tree](https://pastlantern.com/ai/): what to type, how to check the answer, and how assistants and command-line agents differ on approvals and privacy.
- [Pricing and refunds](https://pastlantern.com/buy/)
- [Press kit](https://pastlantern.com/press/): logo, app icon and screenshots.

MCP and command-line guides:

- [MCP server guide](docs/mcp.md), also on the website: <https://pastlantern.com/mcp/> (also in [Dansk](https://pastlantern.com/da/mcp/), [Deutsch](https://pastlantern.com/de/mcp/), [Español](https://pastlantern.com/es/mcp/), [Français](https://pastlantern.com/fr/mcp/), [Italiano](https://pastlantern.com/it/mcp/), [Nederlands](https://pastlantern.com/nl/mcp/), [Norsk](https://pastlantern.com/nb/mcp/), [Português (Brasil)](https://pastlantern.com/pt/mcp/), [Svenska](https://pastlantern.com/sv/mcp/) and [简体中文](https://pastlantern.com/zh/mcp/))
- [Command-line tool guide](docs/cli.md), also on the website: <https://pastlantern.com/cli/>
- Website home page: <https://pastlantern.com/>

## Issues and feedback

Report a bug in PastLantern, request a feature or flag a problem with these documents on the [Issues](https://github.com/lludo/PastLantern/issues) page. For help getting started, see [pastlantern.com/help](https://pastlantern.com/help/). Please never post your assistant token or private family details.

## License

The documentation and example configuration files in this repository are licensed under the [MIT License](LICENSE). The PastLantern macOS application and any app binaries attached to GitHub Releases are proprietary software governed by its [terms of use](https://pastlantern.com/terms/) and are not covered by the MIT License.

Made by Ludovic Landry · [@PastLantern on X](https://x.com/PastLantern)
