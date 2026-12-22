# MarkForge Sync CLI & GitHub Action

Zero-egress (**Runs on Atlassian**) Git docs-as-code CLI & GitHub Action for **MarkForge for Confluence Cloud**.

Compiles **CommonMark, GFM tables, task lists, GitHub Alerts, Mermaid diagrams, local images, and YAML frontmatter** into **schema-validated native Confluence ADF** (`@atlaskit/adf-schema`) — searchable, inline-commentable, Rovo AI-indexable, and PDF-exportable with **zero iframe macros**.

## Quickstart (GitHub Actions)

1. Install **MarkForge** on your Confluence Cloud site from the Atlassian Marketplace.
2. Open your target Confluence space → **Space Settings → Integrations → MarkForge Docs Sync**.
3. Copy the **Inbound Static Web Trigger URL** and click **Generate Sync Token** (`mkf_...`).
4. Add both as GitHub repository secrets:
   - `MARKFORGE_WEBHOOK_URL`
   - `MARKFORGE_SYNC_TOKEN`
5. Add `.github/workflows/markforge-sync.yml`:

```yaml
name: Sync Docs to Confluence (MarkForge)

on:
  push:
    branches: [main]
    paths: ["docs/**"]
  pull_request:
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
