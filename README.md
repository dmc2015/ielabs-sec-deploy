# ielabs-sec-deploy

  Reusable GitHub Actions security pipeline. Applied to a production Rails app; built as a
  drop-in `workflow_call` target for any similarly-shaped Ruby service.

  **Verifiable signing proof:** https://search.sigstore.dev/?subject=https://github.com/dmc2015/ielabs-sec-deploy/.github/workflows/ci.yml

  ## What it does

  A single reusable workflow (`.github/workflows/ci.yml`) that runs on every PR and every
  push to `main`:

  1. Static analysis of application code (Brakeman)
  2. Dependency CVE scan (bundler-audit)
  3. Secret scan across full git history (gitleaks)
  4. Container image vulnerability scan (Trivy — OS layer)
  5. Build, push, and sign the container image (cosign keyless OIDC → GHCR) — `main` only,
  after all gates pass
  6. Baseline DAST against the deployed app (OWASP ZAP) — `main` only, after image
  publishes

  ## Gating matrix

  | Gate | PR | push to main | Behavior |
  |---|---|---|---|
  | Brakeman | runs | runs | **Blocks** on warnings or errors |
  | gitleaks | runs | runs | **Blocks** on any finding |
  | Trivy (image) | runs | runs | **Blocks** on HIGH/CRITICAL, fixed-only |
  | bundler-audit | runs | runs | **Reports** (non-blocking) — pending Rails 7.2 upgrade |
  | build + cosign sign | skipped | runs | Only after prior gates pass |
  | ZAP baseline | skipped | runs | **Reports** (non-blocking) — DAST noise needs triage
  workflow before enforcement |

  ## Adoption

  In a target repo, add `.github/workflows/ci.yml`:

  ```yaml
  name: CI
  on:
    pull_request:
    push:
      branches: [main]

  jobs:
    security:
      uses: dmc2015/ielabs-sec-deploy/.github/workflows/ci.yml@<sha>
      with:
        image_name: ghcr.io/owner/app
        dockerfile_path: Dockerfile
        zap_target: https://your-prod-url.com
        healthcheck_url: https://your-prod-url.com/up
      permissions:
        contents: read
        packages: write
        id-token: write
        pull-requests: read
  ```

  Pin `@<sha>` to a commit from this repo's `main` — never `@main` directly (moving ref).

  ## Findings & triage process

  Scanner output from each run is captured into `infra-sec-docs/` in the target app's
  private repo (not published here). Findings flow into the app's `docs/TODO.md` with:

  - Severity (CRITICAL / HIGH / MEDIUM / LOW)
  - Source scanner
  - Exploitability notes
  - Remediation action + owner

  Remediation prioritized by **exploitability × runtime reachability × EOL risk** — not raw
   CVSS. Active work tracked at the app-repo level; CVE specifics intentionally not
  mirrored to this public repo.

  ## Known tradeoffs

  - **bundler-audit non-blocking.** Rails 7.1.6 (EOL) upgrade to 7.2.x is in flight; it
  clears the bulk of current advisories. Gate flips to blocking once that lands.
  - **ZAP non-blocking.** DAST against prod produces false positives (session handling,
  CSRF tokens, dynamic routes). Blocking without a triage/allowlist path would thrash the
  pipeline. ZAP reports to artifacts + an auto-opened GitHub issue.
  - **Trivy scans OS layer only.** Ruby gems → bundler-audit. npm packages → Dependabot.
  Avoids three scanners fighting over the same findings.
  - **Image published with `:${sha}` + `:latest`.** `:latest` is a shortcut for Railway's
  current pull config; migration to SHA-pinned deploys is planned.

  ## What's intentionally not in scope (yet)

  - CodeQL, actionlint, zizmor — planned additions
  - SLSA L3 provenance attestations beyond cosign signing
  - Terraform + k8s manifests live in a private sibling repo (`dmc2015/iel-infra`) covering VPC, EKS, RDS, add-on IRSA, k8s Deployment/Service/Ingress, scripted spin-up and teardown. Available for code review on request.
