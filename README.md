# Hire My Analyst

**Teach your AI assistant how your M&A firm prepares deal materials.**

A partner changes “Valuation summary” to a sentence about what the analysis shows. She adds a source and an as-of date, then removes a box that repeats the headline. Two weeks later she makes the same edits on another deal.

Hire My Analyst is an open-source toolkit that finds recurring changes like these in PowerPoint, Word and Excel histories. It shows the evidence behind each proposed convention. A reviewer decides whether to approve the draft. The team can then give its existing AI assistant a short, versioned guide for the next assignment.

The goal is to help small and mid-sized advisory firms produce better board materials, information memoranda and analysis with the software they already use. **The firm supplies the standards. The current deal supplies the facts.** A past book can show how the team presents a valuation range. It cannot establish which peers belong in this one.

**Project status**

You can run the review and export workflow locally today. Automated deck production is experimental. The repository was previously called Firm Memory, and this release still installs the `firm-memory` command.

## Try it with a fictional firm

Use Python 3.12 or newer and [uv](https://docs.astral.sh/uv/). The demo creates its own temporary workspace. Once dependencies are installed, it runs locally without an AI account, API key or client files.

```sh
git clone https://github.com/Verdalyze/hire-my-analyst.git
cd hire-my-analyst
uv sync --locked
uv run firm-memory demo
```

The demo follows Kestrel Lane Advisory through **three fictional engagements, ten deliverables and 27 versions**. It finds 58 edits, 50 comments and replies, and five recurring conventions. Three appear below. Open the printed `review.html` path to inspect the evidence.

| What changed in the demo | Evidence | How the next analyst could use it |
| --- | --- | --- |
| A topic heading became a conclusion | 16 edits across 4 deliverables | State what the comparison supports. Qualify the conclusion when the evidence is mixed. |
| A source or note appeared below an exhibit | 15 edits across 7 deliverables | Identify the source, period and units for the current figures. |
| A summary box disappeared | 8 edits across 4 deliverables | Remove a redundant takeaway when the title already makes the point. |

These counts describe the included example. A different firm may prefer short topic headings. Only the demo approves its own draft.

## How it works

1. **Read the work.** Group files by engagement and version. Compare slides, document sections and worksheets. Word tracked changes can preserve a reviewer’s edits even when only one copy survives. Excel number formats can change while the underlying value stays the same.
2. **Find recurring decisions.** Group similar changes and count the deliverables and engagements behind them. The review page shows the proposed rules and examples. A reviewer can distinguish a house convention from an exception on a single deal.
3. **Approve a version.** Check the wording, examples and redactions. Approval binds the export to the reviewed draft hash. A later draft stays separate until another approval.
4. **Use the standard.** Give an assistant the approved instructions or let a compatible client request specific rules over the Model Context Protocol (MCP). This workflow requires no model training.

## What an analyst receives

| File | Purpose |
| --- | --- |
| `standard.md` | The approved guide, including the evidence counts and selected examples |
| `exemplars.jsonl` | Before-and-after examples for tools that need structured data |
| `SKILL.md` | A skill file for a compatible agent |
| `instructions.md` | Concise instructions for an assistant such as ChatGPT, Claude, Gemini or Copilot |

For example, give an approved assistant the current case materials and ask it to apply the guide.

> Prepare the buyer outreach page for Monday’s board meeting. Reconcile last week’s bidders with this week’s list by name. Identify new entrants and withdrawals, even if the count stayed flat. Cite the process log for each change and flag anything we cannot verify.

Losing a strategic buyer matters even if a new bidder keeps the total unchanged. The outreach log establishes who left. The approved guide tells the assistant how the team presents that change.

## Use your own files

**Keep `--model none` in the command for local drafting.** In this release, omitting it when Claude Code is installed can send masked examples and comments to an external model before human review. Ingestion and the rules-only draft run locally. Provider use and SharePoint sync are separate choices.

Start with an authorized copy of a small set of completed engagements. Keep one top-level folder per engagement. Keep the input files, names list and store outside this checkout. The shell examples assume a separate store for one firm. Create `names.txt` with one client name or deal codename per line and include known aliases.

```sh
FIRM="Example Advisory"
ROOT="$HOME/analyst-private"
STORE="$ROOT/store"
uv run firm-memory ingest "$ROOT/matters" --firm "$FIRM" --store "$STORE"
uv run firm-memory standard draft --firm "$FIRM" --store "$STORE" \
  --names "$ROOT/names.txt" --model none
```

An optional `--roles roles.json` on ingestion maps reviewer names to roles. Treat extracted text, comments, local review pages, mirrors and exports as confidential. Check examples for indirect identifiers as well as names. Automated redaction can miss both.

Read the draft’s `review.html`. Once satisfied, replace `DRAFT_ID`, `HASH` and `REVIEWER` below with the reviewed folder’s ID, the printed hash and the reviewer’s name.

```sh
uv run firm-memory standard approve DRAFT_ID --hash HASH --by REVIEWER \
  --firm "$FIRM" --store "$STORE" --names "$ROOT/names.txt"
uv run firm-memory standard list --firm "$FIRM" --store "$STORE"
```

If the standard exceeds the instruction file’s length limit, supply the full reviewed guide separately. The numbered export lives under `$STORE/exports/`. Review the exact files before sharing them. With an approved MCP client, configure the following as a local standard-input/output server command. Use the full path to the checkout and concrete values for the firm and store in the client’s configuration.

```sh
uv --directory /path/to/hire-my-analyst run firm-memory serve --firm "$FIRM" --store "$STORE"
```

With a client, try asking for rules that mention “source”. In the demo, that retrieves the rule behind 15 edits.

The server reads the latest verified approval on each call. Its `house_standard`, `rules` and `exemplars` tools expose the approved material. The calling application can retain or forward what it receives. Use a client and provider your firm has approved for the material.

## Building deal materials

The project also tests how to turn deal evidence into board materials. These experiments draw on public filings and are separate from the private review workflow.

| Experiment | What it does | What to check |
| --- | --- | --- |
| Five-page board book | `firm-memory deck` uses the financial analysis in a public proxy to draft transaction terms, valuation ranges, comparable companies, precedents and a discounted cash flow analysis. It prints the HTML pages to PDF. | Check every calculation and assumption against the filing. This command uses Claude and Chrome. |
| Native PowerPoint | `firm-memory bench run --route native` asks a model for a structured [slide specification](docs/design/slide-spec.md). Code draws editable shapes, labels and tables. | Inspect the [valuation ranges](docs/design/render-football-field.png) and [tables](docs/design/render-tables.png). A valid number can still be attached to the wrong metric. |

The direction is to extend this to operating analysis, buyer outreach and diligence. A revision should preserve the approved template. A first draft should choose an exhibit that answers the question, even when the firm has never produced that exact page. Both need an analyst to check the reasoning and the printed result.

## Optional tools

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

<details>
<summary>Build a public reference library and run a comparison</summary>

The research tools use bank presentations filed with the SEC and the corresponding proxy statements. Keep client material out of `corpus/`. Source documents retain their respective rights. Set `SEC_USER_AGENT` to an accurate contact before downloading. The model-backed steps use Claude Code and may consume paid usage.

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

For a five-page PDF from one harvested deal, use a new output directory.

```sh
uv run firm-memory deck ACCESSION --start "FIRST WORDS" --end "END MARKER" \
  --pack corpus/packs/v1.md --out NEW_FOLDER
```

The [benchmark validity study](docs/research/2026-12-19-benchmark-validity.md) explains why visual similarity, factual accuracy and human preference require separate evaluation. The [anonymisation study](docs/research/2026-12-20-anonymiser-recall.md) describes the limits of automated masking.

</details>

## Project guide

[Architecture](docs/DESIGN.md) · [Terminology](GLOSSARY.md) · [Rule recovery](docs/research/2026-12-20-rule-recovery.md) · [Office file tests](docs/research/2026-12-20-office-robustness.md) · [Apache 2.0 license](LICENSE)

To run the local test suite, use `uv run pytest -q`. Use fictional examples in bug reports. Keep client documents, private exports, credentials and deal names out of issues and pull requests.
