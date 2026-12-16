<p align="center">
  <a href="https://farlook.dev"><img src="https://raw.githubusercontent.com/farlookhq/farlook-claude-code/main/banner.png" width="100%" alt="Farlook"></a>
</p>

<h1 align="center">Farlook for Claude Code</h1>

<p align="center">Check documentation and migration guides with <code>/farlook:web</code> and get the original links.</p>

<p align="center">
  <img alt="Farlook: Plugin" src="https://img.shields.io/badge/Farlook-Plugin-315bff?style=flat-square&amp;labelColor=101830">
  <img alt="Requires: Claude Code" src="https://img.shields.io/badge/Requires-Claude%20Code-273663?style=flat-square&amp;labelColor=101830">
  <a href="https://farlook.dev/dashboard/keys"><img alt="Get an API key" src="https://img.shields.io/badge/Get_an_API_key-315bff?style=flat-square"></a>
</p>

<p align="center"><a href="#install">Install</a> &nbsp;·&nbsp; <a href="#try-it">Example</a> &nbsp;·&nbsp; <a href="#web-tools">Tools</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs">API docs</a> &nbsp;·&nbsp; <a href="https://github.com/farlookhq/farlook-claude-code/issues">Issues</a></p>

---

## Install

Create a [workspace key](https://farlook.dev/dashboard/keys) with `usage`, `search` and `extract` access.
Set it in the environment that launches Claude Code. For a Bash session:

```bash
read -rsp "Farlook API key: " FARLOOK_API_KEY
export FARLOOK_API_KEY
```

```bash
claude plugin marketplace add farlookhq/farlook-claude-code
claude plugin install farlook@farlook-tools
```

Start Claude Code from the same shell. Open `/mcp` to verify the connection.
The [web skill](farlook/skills/web/SKILL.md) is available as `/farlook:web`.

> [!TIP]
> Ask “How many Farlook credits do I have left?” to check your connection without spending credits.

## Try it

```text
/farlook:web Read the React 19 upgrade guide. What replaces ReactDOM.render? Cite the migration example.
```

Look for `createRoot` from `react-dom/client` and a link to the [React upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide).

## Web tools

The plugin connects to `https://farlook.dev/v1/mcp` over Streamable HTTP.
Farlook hosts the server. Only tools allowed by your workspace key appear.

| Tool | Use it to | Key scope |
| :--- | :--- | :--- |
| `search` | Find ranked sources and excerpts | `search` |
| `extract` | Read one public page as Markdown, HTML or text | `extract` |
| `batch_extract` | Read a list of known URLs | `extract` |
| `map` | Discover URLs on a site | `map` |
| `crawl` | Collect a bounded set of pages | `crawl` |
| `research` | Generate a report with citations | `research` |
| `job_status` | Retrieve background results | `jobs` |
| `usage` | Check remaining credits | `usage` |

Batch extraction, mapping, crawling and research return a job ID. Save it and
use `job_status` to resume. [Standard API pricing](https://farlook.dev/pricing) applies.

<details>
<summary><strong>Connection and privacy</strong></summary>

- **401:** Check that Claude Code inherited `FARLOOK_API_KEY` and that the key is active.
- **Missing tool:** Compare your key scopes with the table above, then reconnect.
- **Duplicate tools:** Remove any redundant manual Farlook MCP connection.
- **Data:** Tool arguments, including search queries and URLs, are sent to Farlook.
  Keep secrets out of prompts, URLs and committed configuration.

</details>

---

**More from Farlook** &nbsp; [OpenCode](https://github.com/farlookhq/farlook-opencode) · [Codex](https://github.com/farlookhq/farlook-codex) · [SDKs](https://farlook.dev/docs/sdks)
