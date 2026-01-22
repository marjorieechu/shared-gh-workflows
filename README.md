<<<<<<< HEAD
# shared-gh-workflows
=======
# Shared GitHub Workflows

Reusable GitHub Actions workflows for shift-left security scanning.

## Available Workflows

| Workflow | Purpose | Key Inputs |
|----------|---------|------------|
| `gitleaks.yml` | Secret/credential detection | `scan_path`, `fail_on_leak` |
| `checkov.yml` | IaC security scanning | `directory`, `framework`, `soft_fail` |
| `trivy.yml` | Vulnerability scanning | `scan_type`, `image_ref`, `severity` |
| `sonarcloud.yml` | Code quality & SAST | `project_key`, `organization` |

## Usage

Call these workflows from your repository:

```yaml
jobs:
  secrets-scan:
    uses: YOUR_ORG/shared-gh-workflows/.github/workflows/gitleaks.yml@main

  iac-scan:
    uses: YOUR_ORG/shared-gh-workflows/.github/workflows/checkov.yml@main
    with:
      directory: './terraform'
      framework: 'terraform'

  vulnerability-scan:
    uses: YOUR_ORG/shared-gh-workflows/.github/workflows/trivy.yml@main
    with:
      scan_type: 'image'
      image_ref: 'myapp:latest'

  code-quality:
    uses: YOUR_ORG/shared-gh-workflows/.github/workflows/sonarcloud.yml@main
    with:
      project_key: 'my-project'
      organization: 'my-org'
    secrets:
      sonar_token: ${{ secrets.SONAR_TOKEN }}
```

## Requirements

- For SonarCloud: Set up project at https://sonarcloud.io and add `SONAR_TOKEN` secret
- Workflows must be in a public repo OR same organization for reusable workflow access
>>>>>>> e0bcf27 (actions add)
