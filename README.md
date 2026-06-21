# gh-action-validate-config

Composite GitHub Action that **fails the deploy** if any required secret declared in a project's `config/app-config.yaml` is missing from its `{app}/{env}` AWS Secrets Manager secret. Part of the enpicie env/secrets [keystone](https://github.com/enpicie/platform/blob/main/docs/env-and-secrets.md).

Run it early in `workflow-deploy.yml`, **after** AWS credentials are configured (OIDC role assumed) and **before** any Terraform/deploy step — so a missing secret fails fast instead of mid-deploy.

## Usage

```yaml
permissions:
  id-token: write
  contents: read

steps:
  - uses: actions/checkout@v4

  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: ${{ secrets.AWS_ROLE_ARN_SECRETS_READ }}
      aws-region: ${{ inputs.aws_region }}

  - name: Validate config
    uses: enpicie/gh-action-validate-config@v0.1.0
    with:
      app_name: ${{ inputs.app_name }}
      deployment_env: ${{ inputs.deployment_env }}
      aws_region: ${{ inputs.aws_region }}
      # manifest_path: config/app-config.yaml   # default
```

## Inputs
| Name | Description | Required | Default |
|---|---|---|---|
| `app_name` | App identifier (matches the manifest `app`) | yes | — |
| `deployment_env` | Environment (e.g. `prod`) | yes | — |
| `aws_region` | Region the secret lives in | yes | — |
| `manifest_path` | Path to the manifest | no | `config/app-config.yaml` |

## What it checks
- The manifest exists and is valid YAML.
- The `{app}/{env}` secret is valid JSON (the keystone's JSON-blob shape).
- Every var with `secret: true` **and** `required: true` has a matching key in the secret.

A missing `{app}/{env}` secret is treated as empty (a `::warning::`), so the first deploy reports *which* keys to populate rather than crashing.

## Safety
Only secret-key **names** are ever printed — never values. The secret string is read into a process env var and parsed in-memory; it is never echoed to logs.

## Requirements
- AWS credentials configured in the job before this step (the action only reads `secretsmanager:GetSecretValue`).
- `python3` + `aws` CLI (preinstalled on GitHub-hosted `ubuntu-*` runners).

---
*Part of the [enpicie platform](https://github.com/enpicie/platform). Status: v0.1 — new, not yet exercised in a live pipeline.*
