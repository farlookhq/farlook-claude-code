<p align="center">
  <a href="https://farlook.dev"><img src="banner.png" width="100%" alt="Farlook for Claude Code"></a>
</p>

<p align="center">Check documentation and migration guides with <code>/farlook:web</code> and get the original links.</p>

<p align="center">
  <strong>Claude Code 2.1.292+</strong> &nbsp;·&nbsp; <a href="#install">Install</a> &nbsp;·&nbsp; <a href="#try-it">Example</a> &nbsp;·&nbsp; <a href="#web-tools">Tools</a> &nbsp;·&nbsp; <a href="https://farlook.dev/docs">API docs</a> &nbsp;·&nbsp; <a href="https://github.com/farlookhq/farlook-claude-code/issues">Issues</a>
</p>

## Install

```bash
claude plugin install farlook --marketplace farlookhq/farlook-claude-code
```

Start Claude Code and open `/mcp` to sign in to Farlook.
The [web skill](farlook/skills/web/SKILL.md) is available as `/farlook:web`.

For guest access install `claude plugin install farlook-guest --marketplace farlookhq/farlook-claude-code`
instead and use `/farlook-guest:web`. Keep only one Farlook plugin enabled.

## Connect your workspace

Sign in through your browser and approve a workspace for 30 days as an owner or admin.
Revoke access under [API keys](https://farlook.dev/dashboard/keys).
Guest mode allows five searches and five Markdown previews per IP per rolling 24 hours.
For manual API keys, see [direct MCP](https://farlook.dev/mcp).

> [!TIP]
> Ask “How many Farlook credits do I have left?” to check your connection without spending credits.

## Try it

```text
/farlook:web Read the React 19 upgrade guide. What replaces ReactDOM.render? Cite the migration example.
```

Look for `createRoot` from `react-dom/client` and a link to the [React upgrade guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide).

## Compare two dates

```text
/farlook:rewind Compare https://www.php.net/ on 2026-12-01 and 2026-12-24. Quote the release link and cite both captures.
```

The [Rewind skill](farlook/skills/rewind/SKILL.md) requires workspace `extract` access.
A comparison costs two credits. Dates are cutoffs at 00:00 UTC. Check the actual capture times.

## Farlook Data

Use the workspace [Data skill](farlook/skills/data/SKILL.md) with the matching
permission selected during sign-in (`social` for Social). Try `/farlook:data List
my categories and show the inputs and price for twitter.search`. Catalog reads
are free. Calling a method can spend credits per page. Guest mode has no Data access.

## Web tools

Workspace sign-in uses `https://farlook.dev/v1/mcp/oauth` over Streamable HTTP.
Guest access uses `https://farlook.dev/v1/mcp` without credentials.
Only tools allowed by the granted permissions appear.

| Tool | Use it to | Scope |
| :--- | :--- | :--- |
| `search` | Find ranked sources and excerpts | `search` |
| `extract` | Read one public page as Markdown, HTML or text | `extract` |
| `rewind` | Read a capture, list dates or compare two archived versions | `extract` |
| `contents` | Retrieve up to 10 archived URLs with `snapshotAsOf` | `extract` |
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

- **401:** Sign in again through Claude Code, or check your key if using manual authentication.
- **Missing tool:** Compare your granted scopes with the table above, then reconnect.
- **Duplicate tools:** Remove any redundant manual Farlook MCP connection.
- **Data:** Tool arguments, including search queries and URLs, are sent to Farlook.
  Keep secrets out of prompts, URLs and committed configuration.

</details>

**More from Farlook** &nbsp; [OpenCode](https://github.com/farlookhq/farlook-opencode) · [Codex](https://github.com/farlookhq/farlook-codex) · [SDKs](https://farlook.dev/docs/sdks)
