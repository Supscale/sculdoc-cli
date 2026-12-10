<picture>
	<source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Supscale/sculdoc-cli/main/.github/assets/banner-light.png">
	<img alt="Sculdoc CLI and MCP server: PDF documents, exact at every render" src="https://raw.githubusercontent.com/Supscale/sculdoc-cli/main/.github/assets/banner-dark.png">
</picture>

# Sculdoc CLI

[![npm](https://img.shields.io/npm/v/@supscale/sculdoc-cli)](https://www.npmjs.com/package/@supscale/sculdoc-cli)
[![Node.js](https://img.shields.io/node/v/@supscale/sculdoc-cli)](https://nodejs.org)
[![License](https://img.shields.io/npm/l/@supscale/sculdoc-cli)](https://github.com/Supscale/sculdoc-cli/blob/main/LICENSE)
[![Docs](https://img.shields.io/badge/docs-sculdoc.com-7c3aed)](https://sculdoc.com/en/docs/cli)

Sculdoc from a terminal: sign in through the browser, write, preview and publish PDF templates as code, render
documents and batches, import PDF and Word documents, and send them for signature with Sculdoc Sign. Every command has
a stable `--json` output and stable exit codes, for scripts, CI pipelines and AI agents.

It also serves the **Model Context Protocol** (`sculdoc mcp`): Claude, Cursor, VS Code and any other MCP client can
write, preview and publish templates, render documents and send them for signature, with the same checks as the
commands.

## Why Sculdoc

- **Exact at every render.** The same template version and the same data give the same PDF, today and in ten years:
  the layout engine, the fonts and the assets are frozen with each version.
- **Versioned templates.** Every publication is an immutable version with its changelog. Applications pin the version
  they were tested with, and the data they send is checked against the contract of that version (a JSON Schema).
- **Compliant documents.** PDF/A-2b for archiving, PDF/UA-1 for accessibility, Factur-X invoices, and an advanced
  electronic seal with a time stamp.
- **Sculdoc Sign.** Send any PDF for electronic signature, choose how each signer is verified, and keep the signed
  document with its evidence file.

Applications render the templates through the official SDKs:
[TypeScript](https://github.com/Supscale/sculdoc-node), [Python](https://github.com/Supscale/sculdoc-python),
[Java](https://github.com/Supscale/sculdoc-java), [.NET](https://github.com/Supscale/sculdoc-dotnet),
[PHP](https://github.com/Supscale/sculdoc-php) and [Go](https://github.com/Supscale/sculdoc-go).

## Contents

- [Why Sculdoc](#why-sculdoc)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Sign in](#sign-in)
- [Commands](#commands)
- [MCP server for AI assistants](#mcp-server-for-ai-assistants)
- [For scripts and AI agents](#for-scripts-and-ai-agents)
- [Template directory](#template-directory)
- [Continuous integration](#continuous-integration)
- [Versioning](#versioning)
- [Support](#support)
- [Security](#security)
- [License](#license)

## Installation

```bash
npm install --global @supscale/sculdoc-cli     # Node.js 20 or later
npx @supscale/sculdoc-cli <command>            # or without installing it
brew install supscale/tap/sculdoc              # Homebrew
```

Single executables, which need no Node.js, are attached to each
[release](https://github.com/Supscale/sculdoc-cli/releases) with their SHA-256: Linux (x64 and arm64), macOS (Apple
silicon) and Windows (x64). Check one with `sha256sum -c sculdoc-<os>-<arch>.sha256`.

## Quick start

```bash
sculdoc login                                  # opens the browser to approve this device
sculdoc template init letter && sculdoc template preview letter
```

## Sign in

```bash
sculdoc login            # shows a one-time code and opens https://sculdoc.com/cli/authorize
sculdoc whoami
sculdoc logout           # revokes the token of this device
```

Sign in on the page as usual (password, magic link, the identity provider of your organization, second factor), type
the code the terminal shows, check the device and approve it. The CLI then holds a token of its own, stored in
`~/.config/sculdoc/config.json` (mode 0600): it lasts 30 days, is renewed automatically while used, up to 90 days after
the approval, and is revoked from **My account › Sculdoc CLI**. It acts with your roles in your organizations, never
more: the security of the account, the platform administration and payments stay in the browser. Approve a code only
if you just ran `sculdoc login` yourself.

Another server: `sculdoc login --url https://sculdoc.example.com`. A CI uses an API key of the organization instead:
`SCULDOC_API_KEY` in the environment, with `SCULDOC_URL` for a server other than `https://sculdoc.com` (or
`sculdoc login --key sk_…`).

## Commands

```bash
sculdoc orgs list | use <slug> | create <name>
sculdoc keys list | create <name> [--access render|publish|sign] [--folder <id>] [--allow-ip <cidr>]… | revoke <id>

sculdoc library list                                  # public library: templates to start from
sculdoc template init <dir> [--from <library slug>]   # a blank template, or one copied from the library
sculdoc template draft pull <template> [dir]          # the draft of the organization as a directory
sculdoc template validate [dir]                       # locally (document model, assets, samples), then by the API
sculdoc template preview [dir] [--format png|pdf]     # real engine: PNG pages, or the draft as a PDF
sculdoc template push [dir]                           # create the template if needed, upload assets and fonts, save the draft
sculdoc template publish [dir] --changelog <text>
sculdoc template sync [dir]                           # push and publish when the content changed (CI)
sculdoc template check [dir] [--markdown report.md]   # dry run of the publication and diff, for pull requests
sculdoc template versions | diff --from <n> --to <n> | rollback --version <n> --changelog <text> | docs <template>
sculdoc template list

sculdoc render <template> --version <n> (--data <file> | --sample <name>) [--profile archive] [--seal] [--retention none|until_download|<days>] [--out file.pdf]
sculdoc batch submit <template> --version <n> --items items.json [--output zip|merged|separate] [--out file]
sculdoc batch status <job> [--wait] [--out file]
sculdoc document <id> [--out file.pdf]
sculdoc import <file.pdf|file.docx>… [--batch] [--ocr] [--form auto|ignore] [--mode flow|zones|background]

sculdoc sign send <file.pdf> --signer "Name <address>"… [--approver …] [--cc …] [--sequential] [--evidence-only] [--draft]
sculdoc sign send --render <render id> --signer …
sculdoc sign list | status <id> | remind <id> | cancel <id> | send-draft <id>
sculdoc sign download <id> [--version final|original|prepared] | proof <id> | verify <signed.pdf>

sculdoc model guide                                   # guide for writing templates (people and AI agents, offline)
sculdoc model node <type>                             # one block: properties, allowed values, minimal node
sculdoc model schema [--out model.json]               # JSON Schema of template.sdm.json (offline)
sculdoc model catalog                                 # node types and properties of the model
sculdoc sdk generate --template <slug>@<n> --lang typescript,java,csharp,python --out <dir>
sculdoc mcp                                           # MCP server on stdio, for AI assistants (below)
```

`sculdoc <command> --help` gives the options of a command; `--org <slug>` acts in another organization for one
command.

## MCP server for AI assistants

`sculdoc mcp` serves the Model Context Protocol on stdio, with the credentials of the CLI (`sculdoc login`, or
`SCULDOC_API_KEY` or `SCULDOC_TOKEN`, `SCULDOC_URL` for another server; `SCULDOC_ORGANIZATION`), read again at each
call.

```bash
claude mcp add sculdoc -- npx -y @supscale/sculdoc-cli mcp        # Claude Code
```

```json
{ "mcpServers": { "sculdoc": { "command": "npx", "args": ["-y", "@supscale/sculdoc-cli", "mcp"] } } }
```

(Claude Desktop, Cursor; VS Code: `{ "servers": { "sculdoc": { "type": "stdio", "command": "npx", "args": […] } } }` in
`.vscode/mcp.json`.)

| Tool | |
|---|---|
| `list_templates`, `get_template` | templates of the organization; the IR and samples of the draft or of a version |
| `get_model_schema` | the guide for writing templates; one node type (`node`); `topic`: nodes, expressions, styles, json-schema |
| `search_library` | the public library, to start from |
| `create_template` | from the library, from an IR and samples, or blank |
| `update_draft` | the whole IR, or JSON Patch operations, and samples; answers whether the draft would publish |
| `validate_draft` | the checks of a publication, nothing published; the data contract |
| `preview` | PNG pages rendered by the engine, overflowing frames |
| `publish` | a new version (`confirm: true`) |
| `render` | one PDF, written to a file with `out` |
| `import_document` | a PDF or Word file as a new template |
| `send_for_signature`, `get_envelope` | an envelope of Sculdoc Sign (`confirm: true`, or `draft: true`), its state |

Resources: `sculdoc://guide/template-authoring`, `sculdoc://model/schema`, `sculdoc://model/catalog`,
`sculdoc://model/expressions`, `sculdoc://library/{slug}`. Node ids (ULID) and `meta.id`, `meta.version`, `meta.sdm`
are filled in when missing, here and in the commands that read a template directory.

Safety: publishing and sending for signature require `confirm: true` from the model and, when the client supports MCP
elicitation, the confirmation of the user, shown with exactly what is sent (template and changelog; document, title,
every recipient by role, message). Files are read (PDF or Word only) and written (PDF only) inside the folder the
server starts in, or `SCULDOC_MCP_ROOT`, real paths compared. The commands and the server share one layer of
operations (`src/ops`): same calls, same checks.

## For scripts and AI agents

- `--json` prints the result alone on stdout, errors included:
  `{ "error": { "code", "message", "exitCode", "status", "issues", "hint" } }`. Progress goes to stderr.
- `sculdoc commands --json` describes every command: arguments, options, and the JSON Schema of its output.
- `sculdoc model guide` explains how to write a template (the guide the MCP server gives), `sculdoc model node
  <type>` one block, `sculdoc model schema` gives the JSON Schema of the templates to write; `sculdoc template validate` and
  `sculdoc template preview` check them against the real engine before anything is published.
- Sign-in in two steps: `sculdoc login --no-wait --json` returns `{ userCode, verificationUri }` at once; once the
  user has approved it, `sculdoc login --resume` receives the token.
- In a sandbox: `SCULDOC_TOKEN` (a token of the CLI) or `SCULDOC_API_KEY`, and `SCULDOC_ORGANIZATION`;
  `SCULDOC_URL` only for a server other than `https://sculdoc.com`.

| Exit code | Meaning |
|---|---|
| 0 | success |
| 1 | the operation failed: refused by the API (validation, publication), a failed render, import or check |
| 2 | usage: unknown command or option, missing argument, unreadable file |
| 3 | not signed in, or the token or key is revoked or expired |
| 4 | forbidden: role, key access, second factor or accepted terms missing (the error names the page to open) |
| 5 | not found |
| 6 | conflict with the current state |
| 7 | rate limit or quota |
| 8 | stopped waiting (`--timeout`) |
| 10 | Sculdoc is unreachable or failed (5xx) |

A typical loop of an agent writing a template:

```bash
sculdoc model schema --out model.json                 # what a template may contain
sculdoc template init quote --name "Quote"            # a valid starting point
# … edit quote/template.sdm.json and quote/samples/*.json …
sculdoc template validate quote --json                # issues with their JSON paths
sculdoc template preview quote --json                 # PNG pages to look at, overflowing frames
sculdoc template publish quote --changelog "First version" --json
sculdoc render quote --version 1 --sample example --out quote.pdf --json
```

## Template directory

```
certificate/
  sculdoc.json          { "slug": "certificate", "name": "Calibration certificate", "folderId": "<folder id>" }
  template.sdm.json     the template; each asset has a `path` relative to the directory and its key `sha256:<prefix>`
  samples/*.json        samples, named after their file (at least one: the data contract is derived from them)
  assets/…              files named by the `path` of the assets
  fonts/*.ttf|otf|ttc   fonts of the organization, uploaded by `push` (same file = same font)
```

Before any call, the CLI checks that every asset file has the digest its key announces and that no asset or font
lies outside the directory. `template check` uploads the assets (content-addressed, inert until a version uses them)
but not the fonts, which would change the fonts of every draft of the organization.

## Continuous integration

```yaml
- run: npx @supscale/sculdoc-cli template sync templates/certificate
  env:
      SCULDOC_API_KEY: ${{ secrets.SCULDOC_PUBLISH_KEY }}
```

`SCULDOC_URL` (default `https://sculdoc.com`) points to another server.

Without `--changelog`, `sync` publishes with the changelog `Published from commit <sha>` (`GITHUB_SHA`, or
`CI_COMMIT_SHA` on GitLab). On GitHub, the action [`Supscale/sculdoc-publish-action@v1`](https://github.com/Supscale/sculdoc-publish-action) also comments the dry run on
pull requests.

## Versioning

The CLI follows [Semantic Versioning](https://semver.org). Within a major version, the commands, their options, the
`--json` output and the exit codes only gain additions: scripts and agents written against them keep working. Each
release is described in [CHANGELOG.md](https://github.com/Supscale/sculdoc-cli/blob/main/CHANGELOG.md).

## Support

- [Documentation of the CLI](https://sculdoc.com/en/docs/cli) · [Integration guide](https://sculdoc.com/en/docs/integration)
  · [API reference](https://sculdoc.com/en/docs/api)
- Questions and bug reports: [issues of this repository](https://github.com/Supscale/sculdoc-cli/issues), or
  [contact@supscale.com](mailto:contact@supscale.com).

## Security

Please do not report a vulnerability in a public issue: follow
[SECURITY.md](https://github.com/Supscale/sculdoc-cli/blob/main/SECURITY.md).

## License

See [LICENSE](https://github.com/Supscale/sculdoc-cli/blob/main/LICENSE). Copyright 2026 Supscale.
