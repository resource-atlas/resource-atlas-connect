# Resource Atlas

Find the right data source, API or register, and learn how to get in, what the licence says and what to watch out for.

[Resource Atlas](https://resource-atlas.org) is a catalogue of data sources for AI agents: APIs, registers, statistics, maps, archives, live data, worldwide.
Your AI searches it, you get sources that fit. No account, no key.

This repository only holds the settings that connect your AI to the Atlas. The Atlas itself runs at https://resource-atlas.org.

## Add it

| Your AI | How |
|---|---|
| Claude Code | `claude mcp add --transport http --scope user resource-atlas https://resource-atlas.org/mcp` |
| Codex | `codex mcp add resource-atlas --url https://resource-atlas.org/mcp` |
| Gemini CLI | `gemini extensions install https://github.com/resource-atlas/resource-atlas-connect` |
| Cursor | copy the entry from [mcp.json](mcp.json) into `.cursor/mcp.json` in your home folder |
| Claude on the web, others | see the [guide](https://resource-atlas.org/guide) |

## Ask like this

- Which open sources give air quality measurements for Germany through an API? Tell me the licence of each.
- I need official data on clinical trials. Which sources can I use without a key, and what are their pitfalls?
- Compare two sources for unemployment figures in Europe: access, licence, limits.

## What it can do

| Tool | What it does |
|---|---|
| `search` | finds sources for a need. Reads only. |
| `inspect` | shows what we know about up to 5 sources, side by side. Reads only. |
| `feedback` | reports a wrong entry, or corrects the entry of a source you run. It sends something to us, so your AI should ask you first. |

## Good to know

- The Atlas describes sources and links to them. It does not hold their data, and each provider's own terms apply.
- Search words are kept for 30 days and show us what is missing: [privacy](https://resource-atlas.org/privacy).
- Something wrong or missing? contact@resource-atlas.org

The files in this repository are under the MIT licence. The licence does not cover the Atlas service, its entries or the sources it describes.
