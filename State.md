# State

Manage terraform state operations.

## state import

Generate and apply terraform import blocks from a plan.

```
terranoodle state import [flags]
```

| Flag | Short | Description |
|------|-------|-------------|
| `--config` | `-c` | Path to import config YAML file (required) |
| `--import` | | Generate `import {}` blocks |
| `--mv` | | Execute terraform/terragrunt import commands |
| `--apply` | | Execute the operation (default: preview to stdout) |
| `--dir` | | Working directory (default: current directory) |
| `--var` | | Variable override in `key=value` form (repeatable) |
| `--output` | `-o` | Output file path (default: `imports.tf`) |
| `--plan` | | Path to existing plan JSON (optional, auto-generates if omitted) |
| `--force` | | Overwrite existing output file |

Use `--import` or `--mv` to select the import mode. Without `--apply`, the operation is previewed to stdout.

## state remove

Remove destroyed resources from terraform state without destroying infrastructure.

```
terranoodle state remove [flags]
```

| Flag | Description |
|------|-------------|
| `--dir` | Working directory (default: current directory) |
| `--plan` | Path to existing plan JSON (optional, auto-generates if omitted) |
| `--apply` | Execute state rm commands (default: preview) |

## state rename

Detect resource renames from a terraform plan and generate `moved {}` blocks or execute `terraform state mv` commands.

```
terranoodle state rename [flags]
```

| Flag | Short | Description |
|------|-------|-------------|
| `--moved` | | Generate `moved {}` blocks (required, or use `--mv`) |
| `--mv` | | Execute `terraform state mv` commands (required, or use `--moved`) |
| `--apply` | | Execute the operation (default: preview to stdout) |
| `--dir` | | Working directory (default: current directory) |
| `--plan` | | Path to existing plan JSON (optional, auto-generates if omitted) |
| `--output` | `-o` | Output file path (default: `moved.tf`, only with `--moved`) |
| `--force` | | Overwrite existing output file |

When a single candidate rename is detected, it is automatically confirmed. Ambiguous matches (multiple candidates) are shown as candidates in preview; with `--apply`, you are prompted interactively to select.

## state scaffold

Scaffold an import config YAML from an existing terraform plan.

```
terranoodle state scaffold [flags]
```

| Flag | Short | Description |
|------|-------|-------------|
| `--dir` | | Working directory (default: current directory) |
| `--output` | `-o` | Write to file instead of stdout |
| `--fetch-registry` | | Fetch import ID formats from provider docs |
| `--save` | | Save type templates to central scaffold state |

### Central scaffold state

Known ID templates are stored centrally at `~/.config/terranoodle/scaffold/state/<name>.yml` and automatically pre-fill scaffold output. The `--save` flag persists new templates back to central state for future use.

### Profile configuration

Configure scaffold state routing per profile:

```yaml
profiles:
  gcp:
    scaffold:
      state: gcp
      providers: [google]
```

Or via CLI:

```bash
terranoodle config set --profile gcp scaffold.state gcp
terranoodle config set --profile gcp scaffold.providers google
```

### Workflow example

```bash
# First time: scaffold + fetch + save
terranoodle state scaffold --fetch-registry --save

# Subsequent: pre-filled from central state
terranoodle state scaffold -o config.yaml
```
