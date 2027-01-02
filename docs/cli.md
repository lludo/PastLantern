# PastLantern command-line tool (genealogyctl)

`genealogyctl` is PastLantern’s command-line tool (CLI). Use it in Terminal, in a script, or let an AI agent use it. It can do nearly everything the app does with your library: search, draw charts, add people and photos, import and export a tree, undo and back up.

You don’t need it to use PastLantern. It comes with the app, and it runs on your Mac.

Full reference: <https://pastlantern.com/cli/> (also in [Dansk](https://pastlantern.com/da/cli/), [Deutsch](https://pastlantern.com/de/cli/), [Español](https://pastlantern.com/es/cli/), [Français](https://pastlantern.com/fr/cli/), [Italiano](https://pastlantern.com/it/cli/), [Nederlands](https://pastlantern.com/nl/cli/), [Norsk](https://pastlantern.com/nb/cli/), [Português (Brasil)](https://pastlantern.com/pt/cli/), [Svenska](https://pastlantern.com/sv/cli/) and [简体中文](https://pastlantern.com/zh/cli/))

## Upgrading to 1.2.0

Use PastLantern 1.2.0 or later on every Mac that opens your library. The first time the app or command-line tool opens the library for writing, it upgrades automatically. This can happen at launch. Older versions can’t open the upgraded library.

## Install it

1. In PastLantern, open **Settings → Command Line** and choose **Install…**
2. Pick a folder where Terminal looks for tools, such as `/usr/local/bin`. If your Mac asks for administrator rights, PastLantern gives you one line to paste into Terminal.
3. Open Terminal and check that it answers:

```sh
genealogyctl --version
genealogyctl library status
```

It follows the app’s updates. The same settings show its full path, for a script or an agent that needs it without installing anything.

## Transcribe an exported session

Run `genealogyctl document transcribe-session --help` to see how to create a timed transcript from an exported recording. Use `--participants-consented` only with everyone’s consent. See the [transcription options](https://pastlantern.com/cli/#command-document-transcribe-session).

## Before you start

- **Which library:** it uses the one you last opened in PastLantern. To use another, add `--library` and its path to a command, or set `GENEALOGY_LIBRARY`.
- **Reading or changing:** you can read while PastLantern is open. To make changes, first choose **Close Library** in the app’s File menu.
- **IDs:** people, documents and events are named by an ID. Search prints it. In the examples, replace the words in capitals, such as `PERSON_ID`.
- **Help:** add `--help` to any command. The tool answers in English.

The names and places in the examples below, such as Marie Martin, Lisieux, Rouen and Martin, are fictional examples.

```sh
genealogyctl library locate
genealogyctl library status --library ~/Documents/Martin.genealogylibrary
genealogyctl help research search
```

## What you can do

### Find people and records

```sh
genealogyctl research search "Marie Martin"
genealogyctl research search-all "Lisieux" --kind places --kind documents
genealogyctl research person PERSON_ID
genealogyctl research relatives PERSON_ID --generations 8
genealogyctl research relationship PERSON_ID OTHER_ID
```

### Find events in a place and the towns within it

The gazetteer suggests places by name. To find events, use a place from your library. Replace `PLACE_ID` with the `placeID` from a search result. Include `enclosed=true` to see events in towns within a region, or leave it out for events at just that place.

```sh
genealogyctl call placeSuggestions --set text=Lisieux
genealogyctl research search-all "Lisieux" --kind places
genealogyctl call placeEvents --set place=PLACE_ID --set enclosed=true
```

### Draw charts and write reports

Save a family tree, a relationship, a life or DNA matches as a picture or a PDF. Charts and reports are available in English, French, German, Spanish, Dutch, Swedish, Norwegian Bokmål, Danish, Italian, Brazilian Portuguese, Simplified Chinese and Traditional Chinese. Choose a language with `--language` (`en`, `fr`, `de`, `es`, `nl`, `sv`, `nb`, `da`, `it`, `pt-BR`, `zh-Hans` or `zh-Hant`).

```sh
genealogyctl chart tree PERSON_ID --up 3 --output ~/Desktop/family.pdf
genealogyctl chart relationship PERSON_ID OTHER_ID --output ~/Desktop/cousins.png
genealogyctl chart timeline PERSON_ID --output ~/Desktop/life.png
genealogyctl research report PERSON_ID --output ~/Desktop/marie.md
```

### Add people and events

```sh
genealogyctl research entry person --given Marie --surname Martin --sex F \
  --birth "12 May 1890" --birth-place Lisieux
genealogyctl research entry link --person CHILD_ID --to PARENT_ID --role parent
genealogyctl research entry event --person PERSON_ID --kind occupation \
  --date 1911 --place Rouen --description seamstress
```

### Add photos and documents

PastLantern keeps its own copy, and your file stays where it is. New documents wait in your Inbox until you file them.

```sh
genealogyctl document import ~/Scans/wedding.jpg --title "The wedding in Lisieux"
genealogyctl document list --kind photo --order newest
```

### Bring in a family tree

A GEDCOM or Gramps file is added in steps, so you can see what would change before anything does. Each command prints the ID the next one needs: `source records` and `source review suggest` both take the packet ID from `source prepare`. Nothing joins your tree until the last command. Make a backup first: a published family-tree import can’t be undone.

```sh
genealogyctl source collection "Cousin Paul's tree"
genealogyctl source import ~/Downloads/paul.ged --collection COLLECTION_ID
genealogyctl source prepare ARTIFACT_ID
genealogyctl source records PACKET_ID
genealogyctl source review suggest PACKET_ID --actor "Me" --reason "Paul's tree"
genealogyctl source review plan DRAFT_ID --actor "Me" --reason "Paul's tree" --output plan.json
genealogyctl source review preview plan.json
genealogyctl source review publish plan.json --approved
```

### Export your tree

GEDCOM is the format other genealogy apps read. `--preset share` prepares a copy you can give away: it leaves out living people and everything under a private tag. Add `--leave-out-private` to also leave out what an imported file marked as private.

```sh
genealogyctl export ~/Desktop/for-paul --preset share --leave-out-private
genealogyctl export ~/Desktop/everything --format gramps-xml --copy-media
```

### See what to look for next

```sh
genealogyctl research gaps PERSON_ID
genealogyctl research consistency
genealogyctl completeness
```

To resume a register search, use the work ID of the planned search. The command shows which positions you checked, which are unfinished and which you have yet to visit.

```sh
genealogyctl research register-progress PLAN_ID
```

### Check the Trash before deleting files

Check the full owner review before deleting anything. If you lost the reply to a move or restore, read the current state before trying again. A repeated request can return `revisionConflict` even if the first one succeeded.

```sh
genealogyctl call documentTrashReview
genealogyctl call documentTrashState --set documentID=DOCUMENT_ID
```

### Undo a change

History shows what made each change. Preview an undo before applying it. A published family-tree import cannot be undone.

```sh
genealogyctl history --since 24h
genealogyctl undo OPERATION_ID --preview
```

### Back up and restore

A backup includes your photos and documents. Choose a destination that supports exclusive directory creation, such as an APFS volume. PastLantern refuses exFAT destinations for both operations. Restore creates a new library, leaving the original and the backup in place. Use a new folder name for each destination.

```sh
backup="/Volumes/Backup/Martin $(date +%Y-%m-%d)"
genealogyctl library backup "$backup"
genealogyctl library restore "$backup" ~/Documents/Restored.genealogylibrary
genealogyctl library verify --library ~/Documents/Restored.genealogylibrary --documents
```

## With an AI agent

Agents that work in Terminal, like Claude Code and Codex, can use the tool for you. An agent has the same access as you: it can read the whole library and make most changes without asking. Its provider may receive what it reads. Use one you trust, and make a backup first.

What an agent changes is marked in History as made from the command line, so you can see it. Most changes can be undone in History; a published family-tree import cannot.

To choose what an assistant can read and approve each change yourself, connect it through [MCP](mcp.md) instead.

## In a script

- **Results** are printed as JSON, so another tool can read them.
- **Long lists** come in pages. When the result has a `nextCursor`, pass it back with `--cursor`.
- **Errors** are one JSON object on standard error, with a code that stays the same and a message to read. The exit status is not 0.

```sh
genealogyctl research search Martin | jq -r '.people[].personID'
genealogyctl describe --section errors
```

Every command is listed with its options at <https://pastlantern.com/cli/>.
