<h1 align="center">Hire My Analyst</h1>

<p align="center">
  <strong>Open-source tools for M&amp;A deal teams</strong><br>
  Turn revisions in PowerPoint, Excel and Word into a house style guide your AI assistant can use.
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> &nbsp;·&nbsp;
  <a href="#examples">Examples</a> &nbsp;·&nbsp;
  <a href="#assistant-setup">Assistant setup</a> &nbsp;·&nbsp;
  <a href="#client-files">Client files</a> &nbsp;·&nbsp;
  <a href="docs/DESIGN.md">Architecture</a> &nbsp;·&nbsp;
  <a href="LICENSE">Apache 2.0</a>
</p>

Hire My Analyst compares versions of deal materials, identifies recurring reviewer edits and shows the evidence for each proposed rule. Once a reviewer approves the guide, analysts can use it in their existing AI tools through a file export or a local [MCP server](#assistant-setup).

The experimental PowerPoint renderer builds editable exhibits from structured data. The examples below open at full size.

<p align="center">
  <a href="docs/design/render-football-field.png"><img src="docs/design/render-football-field.png" width="49%" alt="Valuation ranges by method, with the offer price and unaffected share price marked on the chart"></a>
  <a href="docs/design/render-precedents-pilot.png"><img src="docs/design/render-precedents-pilot.png" width="49%" alt="Selected precedent transactions, transaction multiples and the resulting implied share price range"></a>
</p>
<p align="center">
  <a href="docs/design/render-football-field.png">Valuation ranges</a> &nbsp;·&nbsp;
  <a href="docs/design/render-precedents-pilot.png">Precedent transactions</a> &nbsp;·&nbsp;
  <a href="docs/design/slide-spec.md">PowerPoint specification</a>
</p>

## Quickstart

Use [uv](https://docs.astral.sh/uv/) and Python 3.12 or later. The demo runs locally with fictional documents. It requires no API key or AI subscription.

```sh
git clone https://github.com/Verdalyze/hire-my-analyst.git
cd hire-my-analyst
uv run --locked firm-memory demo --out ../hma-demo
```

The command retains the project’s former name, `firm-memory`.

The demo reads **27 versions of 10 deliverables across three engagements**. It identifies 58 edits, 50 comments and replies, and five recurring conventions. Open the printed `review.html` path to inspect the evidence or read the approved guide in `../hma-demo/store/exports/1/standard.md`.

Use a new or empty directory. Only the fictional demo approves its own draft.

## Examples

### From reviewer edits to house rules

These are three changes from Project Falcon in the [sample firm](src/firm_memory/demo.py).

| Document | First draft | Reviewed version |
| --- | --- | --- |
| PowerPoint board deck | Trading comparables | Listed peers are trading close to the top of our proposed range |
| Word board memo | No source line | `Source: management accounts, company filings` |
| Excel valuation model | `0.0` | `0.0"x"` displays a multiple as `8.5x` and keeps the cell numeric |

Across all three engagements, reviewers added a source or note to seven deliverables. A client calling the `rules` tool with `{"query":"source"}` gets this result from the approved demo.

> Reviewers add a source or note line under the content (15 edits across 7 deliverables, 3 matters).

### Applying the guide to a new deal

Suppose a buyer list has 12 names in both March and April. Two firms withdrew and two joined. A chart of monthly totals would hide all four changes.

Give an approved assistant the guide and the current process log.

> Prepare one page for the board on changes in buyer interest. Reconcile the March and April lists by bidder. Show who joined, who withdrew and which parties submitted a bid. Cite the dated log entry for each change. Flag cases where the status is unclear.

The page should reconcile **10 continuing bidders + 2 entrants = 12 active bidders** and identify both withdrawals. Only the process log can establish which buyers submitted bids.

## Assistant setup

Use the numbered export under `store/exports/` in the firm’s private workspace.

| File | Use |
| --- | --- |
| `standard.md` | Read the complete approved guide, examples and evidence counts. |
| `instructions.md` | Give an approved assistant such as ChatGPT, Claude, Gemini or Copilot the short version. |
| `SKILL.md` | Load the instructions in an agent that supports skills. |
| `exemplars.jsonl` | Retrieve individual before-and-after examples programmatically. |

For a client that supports the Model Context Protocol (MCP), the local server communicates over standard input and output. The following command starts it with the fictional firm and waits for a client request.

```sh
uv run --locked firm-memory serve --firm "Kestrel Lane Advisory" --store ../hma-demo/store
```

The server reads the latest verified approval on each call. It exposes `house_standard`, `rules` and `exemplars`. A connected client may store or forward the results.

<details>
<summary>Example MCP client configuration</summary>

Replace both absolute paths. The client launches the process itself.

```json
{
  "mcpServers": {
    "hire-my-analyst": {
      "command": "uv",
      "args": [
        "--directory", "/absolute/path/to/hire-my-analyst",
        "run", "--locked", "firm-memory", "serve",
        "--firm", "Kestrel Lane Advisory",
        "--store", "/absolute/path/to/hma-demo/store"
      ]
    }
  }
}
```

</details>

## Client files

> [!IMPORTANT]
> Keep the source files, store and review pages outside the repository. Use `--model none` for local drafting. In this release, omitting that option when Claude Code is installed can send masked examples and comments to an external model before approval. Automated redaction can miss identifiers.

<details>
<summary>Import a firm's files, review the draft and approve an export</summary>

Start with authorized copies of completed engagements. Keep one subfolder per deal under `matters/` and a separate store per firm. In `names.txt`, list client names, deal codenames and known aliases, one per line.

```sh
FIRM="Example Advisory"
ROOT="$HOME/analyst-private"
STORE="$ROOT/store"
uv run firm-memory ingest "$ROOT/matters" --firm "$FIRM" --store "$STORE"
uv run firm-memory standard draft --firm "$FIRM" --store "$STORE" \
  --names "$ROOT/names.txt" --model none
```

The optional `--roles roles.json` argument to `ingest` maps reviewer names to roles. Check examples for contextual clues as well as names.

Read the draft’s `review.html`. Once satisfied, replace `DRAFT_ID`, `HASH` and `REVIEWER` below with the reviewed folder’s ID, the printed hash and the reviewer’s name.

```sh
uv run firm-memory standard approve DRAFT_ID --hash HASH --by REVIEWER \
  --firm "$FIRM" --store "$STORE" --names "$ROOT/names.txt"
uv run firm-memory standard list --firm "$FIRM" --store "$STORE"
```

If the standard exceeds the instruction file’s length limit, supply the full reviewed guide separately. The numbered export lives under `$STORE/exports/`. Review the exact files before sharing them.

</details>

<details>
<summary>Sync a SharePoint history</summary>

The read-only Microsoft Graph connector copies available Office versions, authors and dates from a site's default document library into the local store. It requires a single-tenant public client registration, delegated `Files.Read.All` and `Sites.Read.All` permissions, and a sign-in. Follow your firm’s approval process before granting access.

```sh
uv run firm-memory graph sync --firm "$FIRM" --store "$STORE" \
  --tenant TENANT_ID --client-id APP_CLIENT_ID \
  --site "HOST.sharepoint.com:/sites/SITE" --folder "Path/To/Matters" --ingest
```

The folder path is relative to the default library. Omit the `Shared Documents/` prefix. Sync can remove local mirror copies of versions that disappear upstream. Maintain backups separately.

</details>

## Development

<details>
<summary>Build a public reference library and run a comparison</summary>

Keep public reference work separate from firm history. The research tools use bank presentations filed with the SEC and the corresponding proxy statements. Keep client material out of `corpus/`. Source documents retain their respective rights. Set `SEC_USER_AGENT` to an accurate contact before downloading. The model-backed steps use Claude Code and may consume paid usage.

```sh
uv run firm-memory harvest --deals 5
uv run firm-memory proxy --deals 5
uv run firm-memory read --deals 5
```

For a comparison, select a slide and the boundaries of the corresponding proxy section. Review the facts and rubric before approval. The commands use placeholders for the slide JSON, text boundaries and identifiers. Create the tasks before building the pack so the builder can exclude the task companies. Include other companies in the input pool.

```sh
uv run firm-memory task new --slide SLIDE_JSON --start "FIRST WORDS" --end "END MARKER"
uv run firm-memory task approve TASK_ID
uv run firm-memory pack build --name v1
uv run firm-memory library build --root corpus --pack corpus/packs/v1.md --out library.json
uv run firm-memory bench run --model opus --pack corpus/packs/v1.md --limit 5
uv run firm-memory bench judge RUN_ID
uv run firm-memory judge
uv run firm-memory report
```

Pass `--library /path/to/library.json` to `serve` to enable the `visual_types` and `visual_type` tools. Public examples can suggest how to present a comparison. Firm approval and current deal evidence still govern the work.

For a five-page PDF from one harvested deal, use a new output directory. This route uses Claude and Chrome. The separate `bench run --route native` experiment produces editable PowerPoint. Verify figures, assumptions and labels against the filing in either case.

```sh
uv run firm-memory deck ACCESSION --start "FIRST WORDS" --end "END MARKER" \
  --pack corpus/packs/v1.md --out NEW_FOLDER
```

The [benchmark validity study](docs/research/2026-12-19-benchmark-validity.md) explains why visual similarity, factual accuracy and human preference require separate evaluation. The [anonymisation study](docs/research/2026-12-20-anonymiser-recall.md) describes the limits of automated masking.

</details>

[Architecture](docs/DESIGN.md) · [Terminology](GLOSSARY.md) · [Rule recovery](docs/research/2026-12-20-rule-recovery.md) · [Office file tests](docs/research/2026-12-20-office-robustness.md) · [Apache 2.0 license](LICENSE)

Run the test suite with `uv run --locked pytest -q`. For a bug report, include the command, Python version, expected result and a small fictional input. Keep private documents and exports out of issues and pull requests.
