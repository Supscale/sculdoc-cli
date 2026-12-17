# @supscale/sculdoc-cli

## 0.3.2

### Patch Changes

- 793a116: `sculdoc mcp` now runs on version 2 of the official MCP SDK and speaks the 2026-07-28 revision of the protocol (no handshake, confirmations of the user as input requests) as well as the 2025 revisions. New tool `get_import`: the state of an import started by `import_document`. The tools of the MCP server are shared with the hosted server of Sculdoc.
- 9f07fb1: Requires `zod` 4.6.7 or later, past the security advisory reported against earlier 4.6 releases. Dependencies of the CLI are otherwise unchanged.

## 0.3.1

### Patch Changes

- 743d89d: `SCULDOC_API_KEY` (or `SCULDOC_TOKEN`) alone now signs in against `https://sculdoc.com`, as the help said: `SCULDOC_URL` is needed only for another server. The MCP server (`sculdoc mcp`) follows the same rule.

## 0.3.0

### Minor Changes

- 93935b1: `sculdoc template validate` accepts the charts of amendment 57 of the document model: pie and donut, grouped, stacked and 100 % stacked bars (vertical or horizontal), area, combined series, second vertical axis, logarithmic scales, value labels, reference lines, tolerance bands and asymmetric error bars.
- 2d7309a: `sculdoc mcp`: an MCP server (stdio) for AI assistants (Claude Code, Claude Desktop, Cursor, VS Code…), signed in like the CLI. Thirteen tools: `list_templates`, `get_template`, `get_model_schema`, `search_library`, `create_template`, `update_draft` (whole document or JSON Patch), `validate_draft`, `preview` (PNG pages), `publish`, `render`, `import_document`, `send_for_signature`, `get_envelope`; resources for the guide for writing templates, the JSON Schema, the catalogue of blocks and the expressions. Publishing and sending for signature need `confirm: true` and, when the client can ask, the confirmation of the user; files are read and written only inside the folder of the server (`SCULDOC_MCP_ROOT`). The CLI and the server share one layer of operations. `template validate`, `push`, `sync`, `check` and `preview` now give a ULID to every node without one and fill `meta.id`, `meta.version` and `meta.sdm`, written back to `template.sdm.json`.
- 770686c: **The CLI is public: `@supscale/sculdoc-cli` on npm** (formerly `@sculdoc/cli`, private), one bundled script with no
  dependency to install (`npm install --global @supscale/sculdoc-cli`, or `npx @supscale/sculdoc-cli`). The single
  executables of the releases now come with their SHA-256 (`sculdoc-<os>-<arch>.sha256`).
  
  **Sign-in through the browser.** `sculdoc login` shows a one-time code and opens `/cli/authorize`: the user signs in as
  usual (password, magic link, identity provider of the organization, second factor), types the code, checks the device
  and approves it. The CLI then holds a token of its own (`scli_…`): 30 days, renewed automatically up to 90 days after the
  approval, revocable from My account; it acts with the roles of the user and never reaches the security of the account,
  the platform administration, the identity provider, the transfer or deletion of an organization nor the payment
  (`403 cli.forbidden`). `--no-wait` then `--resume` sign an agent in in two steps; `--key sk_…`, `SCULDOC_API_KEY` and
  the new `SCULDOC_TOKEN` and `SCULDOC_ORGANIZATION` remain for CI and sandboxes. `sculdoc logout` revokes the token.
  
  **Every function from a terminal.** New commands: `whoami` (account, organizations, token), `orgs list|use|create`,
  `keys list|create|revoke`, `library list`, `template list|init|draft pull|draft push|preview|versions|diff|rollback`
  (`init --from <library slug>` copies a template of the library), `batch submit|status`, `import --form` and
  `--template`, `sign send|send-draft|list|status|remind|cancel|download|proof|verify`, `model schema` (JSON Schema of
  `template.sdm.json`, offline) and `model catalog`, `--org` on every command.
  
  **For scripts and AI agents.** `--json` on every command prints the result alone, and the errors as
  `{ "error": { code, message, exitCode, status?, issues?, hint? } }`; `sculdoc commands --json` describes every command,
  its options and the JSON Schema of its output. **Exit codes are now stable** (a change for scripts that tested 2 when
  signed out): 0 success, 1 failed, 2 usage, 3 not signed in or token expired, 4 forbidden, 5 not found, 6 conflict,
  7 rate limit or quota, 8 stopped waiting, 10 unreachable.
  
  **API** (TypeScript client types): the routes of the sign-in of the CLI, `POST /cli/device`, `POST /cli/token`,
  `GET /cli/device/{code}`, `POST /cli/device/{code}/approve|deny`, `POST /cli/token/renew`, `DELETE /cli/token`, the
  devices of the account, `GET|DELETE /me/cli-tokens` and `DELETE /me/cli-tokens/{id}`, and the error codes
  `cli.authorization_pending`, `cli.slow_down`, `cli.expired_token`, `cli.access_denied`, `cli.invalid_device_code`,
  `cli.code_invalid`, `cli.token_invalid`, `cli.renewal_exhausted` and `cli.forbidden`. The audit journal records
  `cli.authorized` and `cli.revoked`.
- 74dc4f6: Word imports (session 61): `POST /imports` accepts a Word document (`.docx`, `.dotx`, `.docm`, recognized by its content, not its name), imported alone and in flow mode; `source.type` (`pdf` or `docx`) in `Import`; `POST /imports/uploads` takes an optional `{ type: "docx" }` body and returns `type`; new codes `docx.legacy_doc`, `docx.encrypted`, `docx.invalid`, `docx.mode`, `docx.batch`, `docx.ocr`, `docx.too_large` and the `docx.*` warnings of the report; an optional multipart `reference` part (the PDF of the Word document, shown beside the draft in the review) read back by `GET /imports/{id}/reference`, `reference` in `Import`, `import.reference` error; `run` of `PreviewSpan` (the run of a value in its node). The TypeScript client (`imports.create`) and the CLI (`sculdoc import letter.docx`) announce a Word document by its signature.
- da0af04: Library templates have three more categories: `hr` (human resources), `legal` (legal and administrative) and `quality` (quality and industry).
- 05f6947: **Open source under the Apache License 2.0.** The six official clients are now licensed under Apache-2.0 (formerly unlicensed): every package ships its `LICENSE` and `NOTICE` files, and declares the license in its metadata (`package.json`, `pyproject.toml`, `pom.xml`, `.csproj`, `composer.json`). The CLI and the GitHub action are free to use under their own license (`LICENSE` file), which allows using them, commercially included, but not modifying or reusing their code. The CLI (npm package and binaries) and the action now ship `THIRD_PARTY_NOTICES.md`, the licenses of the open source packages they bundle. Their metadata now links to their public repositories (`Supscale/sculdoc-node`, `sculdoc-python`, `sculdoc-java`, `sculdoc-dotnet`, `sculdoc-php`, `sculdoc-go`, `sculdoc-cli`) and shares one set of keywords.
  
  **Public registries.** The Python client is published on PyPI (`pip install sculdoc-client`), next to the TypeScript client and the CLI on npm. No change of behavior.
- 705c2fa: Retention chosen by the caller. Renders and jobs accept `retention`: `{ mode: 'days', days }` (bounded by the plan), `{ mode: 'until_download' }` (deleted after its first download, 24 hours at the latest) or `{ mode: 'none' }` (synchronous renders only: the PDF is handed back and never stored). Sculdoc always keeps the journal of the render, its manifest and the SHA-256 of the PDF. The rendered PDF exposes the retention applied (`x-sculdoc-retention`); `Render` and `Job` carry `retention` and `documentStored`; a document not kept answers `410 document.not_retained` with its render (the typed 410 error exposes it). The JSON response of a synchronous render has a nullable `document` and the PDF in `content` when it is not stored (breaking for code that assumed a document). Sculdoc Sign: `keepDocuments: false` keeps the evidence without the documents; the public verification says `documentRetained`. New error codes: `retention.legal_hold`, `retention.exceeds_plan`, `retention.mode_not_allowed`, `retention.async_none`, `retention.days_required`, `document.not_retained`, `sign.document_not_retained`. CLI: `sculdoc render --retention none|until_download|<days>` (with `--out`, a document not stored is written from the response), `sculdoc batch submit --retention until_download|<days>`, `sculdoc sign send --evidence-only`; the `--json` output of `render` has a nullable `document` and an optional `content`.

### Patch Changes

- 04fd0fe: Package pages in English. Every client has a complete README (installation, quick start, authentication, synchronous renders, jobs and batches, data contracts, typed errors with their codes, retries and idempotency, pagination, webhooks, method reference), complete package metadata (description, keywords, links to the integration guide and the API reference) and documented public API (JSDoc, docstrings, Javadoc, XML comments). The example of each client validates data, renders a pinned version, runs a batch and handles a typed error; it is run against a local API in CI. The TypeScript package also ships its examples and CHANGELOG, and its source maps embed their sources. The CLI help lists its environment variables and links the documentation. The Java package also ships a javadoc jar. No change of behavior, except the default changelog of `sculdoc template sync` and of the action, now `Published from commit <sha>`.
  
  Java client fixes: `validate(template, version, data)` sent the empty inline document `ir` that the generated model starts with, so the API checked an empty document instead of the data (`meta`, `masters`, `body`: invalid input) and the call could not succeed; `submitJob` and `runJob` sent an empty `items` list with a single-document job. Both empty defaults are now left out.

## 0.2.0

### Minor Changes

- a834b0a: **CLI up to date with M4 to M7.** New command `sculdoc import <file.pdf>…`: upload through a signed URL (50 MB), batch of 2 to 50 exemplars (`--batch`, `--clusters reject|largest`), `--mode flow|zones|background` (`flow` by default), `--ocr`, `--llm` / `--no-llm`, `--profile`, `--name`, `--folder`, wait (`--no-wait`, `--timeout`), report or `--json`, exit code 1 when the import fails (API key with `publish` access). The embedded document model, which reads `template.sdm.json` before anything is sent, follows its amendments of M4 to M7 (flow import, headers and footers, page numbers, imported tables…): a template using them was refused locally by 0.1.0. `sdk generate` embeds the 0.2 clients of the four languages.

  **API behavior** (also affects 0.1.0): `template check`, `push`, `publish` and `sync` receive the publication refusals of M4 to M7 (constraints of the profiles, reserved root `page`, engine version, features of the plan; see the changeset of the clients on drafts and publication).
