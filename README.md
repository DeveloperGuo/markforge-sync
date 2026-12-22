# MarkForge Sync CLI & GitHub Action

Zero-egress (**Runs on Atlassian**) Git docs-as-code CLI & GitHub Action for **MarkForge for Confluence Cloud**.

![MarkForge: Git Markdown to Native Confluence ADF](./docs/assets/markforge-hero.png)

Compiles **CommonMark, GFM tables, task lists, GitHub Alerts, local images, YAML frontmatter, and Mermaid code blocks** into **schema-validated native Confluence ADF** (`@atlaskit/adf-schema`) — searchable, inline-commentable, Rovo AI-indexable, and PDF-exportable with **zero iframe macros**.

> **Mermaid note:** To keep zero external egress on Atlassian Forge, fenced ```` ```mermaid ```` blocks are synced as native syntax-highlighted Confluence code blocks (searchable and copyable). For diagram images, commit pre-rendered PNG/SVG files and reference them with standard Markdown image syntax (`![Diagram](./diagram.png)`).

## Quickstart (GitHub Actions)

1. Install **MarkForge** on your Confluence Cloud site from the Atlassian Marketplace.
2. Open your target Confluence space → **Space Settings → Integrations → MarkForge Docs Sync**.
3. Copy the **Inbound Static Web Trigger URL** and click **Generate Sync Token** (`mkf_...`).
4. Add both as GitHub repository secrets:
   - `MARKFORGE_WEBHOOK_URL`
   - `MARKFORGE_SYNC_TOKEN`
5. Add `.github/workflows/markforge-sync.yml` (syncs on merges to `main`, validates only on PRs so draft PRs never overwrite Confluence):

```yaml
name: Sync Docs to Confluence (MarkForge)

on:
  push:
    branches: [main]
    paths: ["docs/**"]

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: DeveloperGuo/markforge-sync@v1
        with:
          docs-dir: docs
          space-key: ENG
          webtrigger-url: ${{ secrets.MARKFORGE_WEBHOOK_URL }}
          token: ${{ secrets.MARKFORGE_SYNC_TOKEN }}
```

### Optional: Validate Docs on Pull Requests (No Confluence Writes)

```yaml
name: Validate Docs (MarkForge)

on:
  pull_request:
    paths: ["docs/**"]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - run: |
          curl -sSLo /tmp/markforge-cli.cjs https://raw.githubusercontent.com/DeveloperGuo/markforge-sync/v1/dist/cli.cjs
          node /tmp/markforge-cli.cjs validate docs/
```

## Local Validation

Validate every Markdown file in a directory against the official Confluence ADF JSON Schema before merging:

```bash
node dist/cli.cjs validate docs/
```

## Documentation, Security & Support

- **Documentation:** https://developerguo.github.io/markforge-sync/
- **Privacy Policy:** https://developerguo.github.io/markforge-sync/privacy.html
- **Terms / EULA:** https://developerguo.github.io/markforge-sync/terms.html
- **Support & Security Contact:** `developerguo@gmail.com` or [GitHub Issues](https://github.com/DeveloperGuo/markforge-sync/issues) (response SLA: 2 business days)
