# Reusable Workflows

This directory contains reusable workflows exposed through `workflow_call`.

Use these when you want a calling repository to delegate an entire job or pipeline stage to this repository. Use the composite actions under `.github/actions/` when you want the calling repository to keep job control and compose the steps itself.

## Available workflows

- `gitleaks.yml`
- `checkov.yml`
- `trivy.yml`
- `sonarcloud.yml`
- `node-ci.yml`
- `docker-build-push.yml`
