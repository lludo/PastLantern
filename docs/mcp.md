# PastLantern MCP server

Connect Claude, Cursor, Claude Code, Codex or any MCP client on your Mac to your family tree in [PastLantern — Genealogy](https://pastlantern.com/), a native genealogy app for Mac.

PastLantern ships its own MCP (Model Context Protocol) server. The server is part of the PastLantern app; there is nothing to install from this repository.

- **MCP setup guide:** <https://pastlantern.com/mcp/>
- **Download PastLantern for Mac:** <https://pastlantern.com/help/#download> (direct: <https://pastlantern.com/download/PastLantern.zip>)
- **Prompts for Claude and Codex:** <https://pastlantern.com/ai/>
- **Command-line tool:** [cli.md](cli.md) · <https://pastlantern.com/cli/>

Use PastLantern 1.2.0 or later on every Mac that opens your library. The first time the app or command-line tool opens the library for writing, it upgrades automatically. This can happen at launch. Older versions can’t open the upgraded library. See the [release notes](https://pastlantern.com/releases/).

## Requirements

- A Mac with Apple silicon running macOS 26 or later.
- PastLantern installed, with your family library opened once.
- An MCP client that runs **on your Mac**. A client that runs only in a web browser cannot reach your library.

## What it can do

Once connected, your assistant can:

- read the people, families, events, sources and open questions you allow it to see;
- find research gaps (missing parents, dates and places) and likely conflicts (dates that disagree, impossible ages);
- show how two people are related and list ancestors or descendants up to 12 generations;
- search documents, read transcriptions, and look at document images and portraits, if you allow it;
- summarise DNA matches and how they fit the tree, if you allow it;
- draw family charts, relationship paths, timelines and DNA connection charts as images or PDFs, labelled in English, French, German, Spanish, Dutch, Swedish, Norwegian Bokmål, Danish, Italian, Brazilian Portuguese, Simplified Chinese and Traditional Chinese;
- write a Markdown research report on one person;
- **suggest** changes for you to review. An assistant connected through MCP cannot change your library directly. Open **Research → Review** to accept, edit or reject proposed changes one person at a time. When you reject a change, you can record the reason and choose whether to share it with the assistant.

PastLantern does not include an AI assistant of its own. You connect the assistant you choose, and it searches the web and record sites with its own tools.

## Setup

1. In PastLantern, open **Settings → Assistants** and choose **Add Assistant…**
2. Give it a name and choose what it may read. It starts with people only; turn on documents, document images, transcriptions, DNA or *Propose changes* if you want them. You can change this at any time.
3. Confirm with Touch ID or your Mac password.
4. PastLantern shows the configuration to copy, with your own library path and token filled in. The token is shown once; if you lose it, choose **New Token…**
5. Add that configuration to your assistant (see below), restart the assistant and ask: *“What’s in my family library?”*

Replace `/Users/you/Family.genealogylibrary` with the path of your library and `plk_…` with the token PastLantern shows you. Never commit or share a real token.

The commands below show `plk_…` as a placeholder. Pasting a real token directly into a Terminal command can leave it in your shell history or in process arguments, so prefer the configuration file PastLantern gives you (or an environment variable), and keep that file readable only by your user account.

The download currently arrives as a file and app named `Genealogy`, which is PastLantern, so the tool’s path starts with `/Applications/Genealogy.app/`.

### Claude Desktop or Cursor (stdio)

Add the `pastlantern` entry to `mcpServers` in the assistant’s settings file and keep the entries already there. In Claude Desktop, **Settings → Developer → Edit Config** opens that file. In Cursor the file is `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "pastlantern": {
      "command": "/Applications/Genealogy.app/Contents/Helpers/genealogyctl",
      "args": ["mcp", "--library", "/Users/you/Family.genealogylibrary"],
      "env": { "GENEALOGY_MCP_TOKEN": "plk_…" }
    }
  }
}
```

The assistant starts the tool itself, so this works whether PastLantern is open or closed. See [`examples/claude_desktop_config.json`](../examples/claude_desktop_config.json) and [`examples/cursor_mcp.json`](../examples/cursor_mcp.json).

### Claude Code (local HTTP)

Turn on **Let assistants connect through this app** in **Settings → Assistants**, then run this once in Terminal. It works while PastLantern is open.

```sh
claude mcp add --scope user --transport http pastlantern http://127.0.0.1:48625/mcp --header "Authorization: Bearer plk_…"
```

With a new token or address, run `claude mcp remove pastlantern --scope user` first, then the new command.

### Codex (stdio)

```sh
codex mcp add pastlantern --env GENEALOGY_MCP_TOKEN=plk_… -- /Applications/Genealogy.app/Contents/Helpers/genealogyctl mcp --library ~/Family.genealogylibrary
```

PastLantern does not need to be open.

### Any other MCP client

- **The client starts the tool:** give it the command, arguments and token from the Claude Desktop example above.
- **The client uses an address:** give it `http://127.0.0.1:48625/mcp` and the header `Authorization: Bearer plk_…`. PastLantern must be open, with **Let assistants connect through this app** turned on.

## Things to ask

- “Whose parents are missing in my tree, and where should I look next?”
- “How are Achilles and Zeus related? Draw it for me.”
- “Check what I have on Apollo for mistakes, and find a record for his birth.”
- “Read this birth record and suggest what to add.”
- “Look at the documents in my Inbox and tell me who each one is about.”
- “Does this DNA match fit my tree?”
- “Write a report on Athena in French.”

These examples use PastLantern’s Greek gods sample library. More starter prompts: <https://pastlantern.com/ai/>

## Tools

You do not need to call these yourself; the assistant picks the right one.

| Area | Tools |
| --- | --- |
| People and family | `library_overview`, `search_people`, `search_places`, `get_person`, `list_relatives`, `relationship_path` |
| Research | `find_research_gaps`, `find_conflicts`, `get_fact_sources`, `list_open_questions`, `export_research_report` |
| Documents and photos | `search_documents`, `get_person_documents`, `list_inbox`, `get_document`, `get_document_image`, `read_transcription` |
| DNA | `get_dna_summary` |
| Charts | `render_tree_slice`, `render_relationship_path`, `render_timeline`, `render_dna_connections` |
| Suggestions | `describe_update_types`, `propose_change`, `list_my_proposals`, `get_proposal_status`, `withdraw_proposal` |
| Quick Notes | `list_assigned_notes`, `return_note_result` |
| Prompts | `research_person`, `break_brick_wall`, `verify_with_sources`, `family_chart`, `investigate_question`, `quick_notes` |

### Working with records

- `get_fact_sources` returns the citations visible to this assistant. An empty list can mean the assistant lacks access to the sources.
- For a closer look at a page, repeat the `documentId`, `artifactId`, `page` and `pageKey` from `get_document_image`. Give `region` as x, y, width and height in fractions of the upright page, starting at the top left.
- To check spelling variants in `read_transcription`, pass comma-separated words in `checkTerms`. Choose a `revisionId` if the record has multiple layers. Counts cover one complete layer up to 64 KB.
- Use the `investigate_question` prompt to continue an open question, review past searches and compare explanations.

The server provides `genealogy://guide` and `genealogy://person/{id}`. For research methods, read `genealogy://skills/lookup`, `genealogy://skills/intake` or `genealogy://skills/review`. Clients that support only tools can pass `skill` to `library_overview`.

## Privacy and control

- The server runs on your Mac and answers only on your Mac. PastLantern has no server that receives your family records.
- Your assistant’s provider may receive what the assistant reads. If you want the AI processing to happen on your Mac as well, use an assistant whose AI model runs there too.
- You choose what each assistant may read: people (always on), documents, document images, transcriptions, DNA, and whether it may propose changes.
- Living people, meaning people marked as living in your library, are protected. A new assistant sees them as a private placeholder by default; you can leave them out entirely, show name and sex only, or show everything.
- In free text such as notes, questions and titles, PastLantern looks for full names. A first name or address can still be visible.
- Records you marked private, people and facts under a sensitive tag, and unlinked documents are kept back unless you allow them. Detected faces of people the assistant cannot see are masked in photos.
- Changes are proposals you review. Accepted changes can be undone in History, and you can pause proposals for an assistant at any time.
- **Recent Activity** in Settings → Assistants lists each request. **Revoke** stops an assistant at its next request.
- Text from documents is returned as quoted data, marked as not being instructions.

Privacy policy: <https://pastlantern.com/privacy/>

## For developers

| | |
| --- | --- |
| Transports | stdio through `genealogyctl mcp`; Streamable HTTP at `http://127.0.0.1:48625/mcp` with JSON replies (the app shows the address if the port changes) |
| Protocol versions | `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26` |
| Starting a session | With `2026-07-28`, use `server/discover` and send `io.modelcontextprotocol/protocolVersion` and `io.modelcontextprotocol/clientCapabilities` in `params._meta` on every request. The three earlier versions start with `initialize`. |
| Authentication | One token per assistant: `GENEALOGY_MCP_TOKEN` or `--token` for stdio, `Authorization: Bearer` for HTTP |
| Permissions | `people`, `documents`, `documentImages`, `transcriptions`, `dna`, `propose` |
| Limits | 30 proposals an hour, 200 changes per proposal, 500 changes waiting for review. Up to 16,384 characters for a note, 64 KB for a transcription and 50 MB for a file |

These limits apply to the MCP connection. An agent that can also run Terminal commands (such as Claude Code or Codex) may be able to invoke `genealogyctl` directly with your full macOS user access.

Assistants can also be managed from Terminal with `genealogyctl assistant add|confirm|list|change|revoke|log|proposals|accept|reject|undo`; see <https://pastlantern.com/mcp/>.

## Troubleshooting

- **The assistant doesn’t list PastLantern:** quit the assistant completely and open it again. If it uses the address, check that PastLantern is open and *Let assistants connect through this app* is on.
- **“No grant” or “unauthorized”:** the token is wrong or was replaced. Choose **New Token…** and copy the new setup.
- **“PastLantern could not open the library”:** the library was moved or renamed; update the path after `--library`.
- **Keychain prompt for “PastLantern assistant confirmations”:** the tool is checking that you approved this assistant. Check that the prompt names `genealogyctl`, then enter your Mac password and choose **Always Allow**.
- **It says its access waits for you to confirm it:** the assistant was added or changed from Terminal. Choose **Confirm…** in Settings → Assistants.
- **It worked, then stopped connecting:** if another app was using the port, PastLantern picked a new address. Settings → Assistants shows it. The address also stops when a free session with a tree of more than 20 people ends.
- **It says someone is private, or finds no DNA or photos:** that is what you allowed. Change it in Settings → Assistants.

More: <https://pastlantern.com/mcp/> · Help: <https://pastlantern.com/help/> (leave out your token and family details).
