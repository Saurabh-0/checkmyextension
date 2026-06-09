# CheckMyExtension GitHub Action

Automatically audit your Chrome/Firefox/Edge extension on every PR. Fails the check if violations are found or score drops below your threshold.

## Quick Start

```yaml
# .github/workflows/extension-audit.yml
name: Extension Audit

on:
  pull_request:
    paths:
      - 'manifest.json'
      - 'src/**'
      - 'background.js'
      - 'content.js'

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Audit Extension
        uses: checkmyextension/audit-action@v1
        with:
          api-key: ${{ secrets.CHECKMYEXTENSION_API_KEY }}
          manifest-path: manifest.json
          min-score: 80
          store: chrome
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `api-key` | ✅ | — | Your API key from [dashboard](https://solvix.shaadimitra.in/dashboard) |
| `manifest-path` | ❌ | `manifest.json` | Path to manifest.json |
| `min-score` | ❌ | `80` | Minimum score (0–100) to pass |
| `store` | ❌ | `chrome` | Target store: `chrome`, `firefox`, `edge`, `brave` |
| `fail-on-critical` | ❌ | `true` | Fail if any CRITICAL violations found |
| `post-comment` | ❌ | `true` | Post summary comment on PR |

## Outputs

| Output | Description |
|--------|-------------|
| `score` | Audit score (0–100) |
| `status` | `COMPLIANT` / `NEEDS_REVIEW` / `NON_COMPLIANT` |
| `violations-count` | Total violations found |
| `critical-count` | Number of CRITICAL violations |

## Use outputs in later steps

```yaml
- name: Audit Extension
  id: audit
  uses: checkmyextension/audit-action@v1
  with:
    api-key: ${{ secrets.CHECKMYEXTENSION_API_KEY }}

- name: Show Score
  run: echo "Score is ${{ steps.audit.outputs.score }}/100"
```

## PR Comment Preview

When `post-comment: true` (default), the action posts a summary on the PR:

```
✅ CheckMyExtension — Score: 94/100 — CHROME
Status: COMPLIANT

| Severity | Count |
|----------|-------|
| 🔴 Critical | 0   |
| 🟠 High     | 1   |
| 🟡 Medium   | 2   |
| 🔵 Low      | 1   |

✨ No critical violations found!
```

## Get an API Key

1. Sign up at [solvix.shaadimitra.in](https://solvix.shaadimitra.in/signup)
2. Go to Dashboard → API Keys → Generate Key
3. Add it as a repository secret: **Settings → Secrets → `CHECKMYEXTENSION_API_KEY`**

Free plan includes 3 audits/month. [Upgrade to Pro](https://solvix.shaadimitra.in/pricing) for 500/month.
