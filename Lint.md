# Lint

Validate terragrunt configs against their referenced terraform modules.

## Usage

```
terranoodle lint [flags]
```

| Flag | Short | Description |
|------|-------|-------------|
| `--dir` | `-d` | Directory to lint (default: current directory) |
| `--all` | | Lint all subdirectories recursively |
| `--config` | | Path to config file (default: auto-discover) |
| `--strict` | | Treat warnings as errors |

Strict mode is automatically enabled when the `CI` environment variable is set.

## Configuration

Lint behavior is configured through two optional files that are merged together, with project config taking precedence over global config.

### Project config

`.terranoodle.yml` — `terranoodle` walks up from the lint directory to find it.

### Global config

`os.UserConfigDir()/terranoodle/config.yml` — platform paths:

- **Linux**: `$XDG_CONFIG_HOME/terranoodle/config.yml` or `~/.config/terranoodle/config.yml`
- **macOS**: `~/Library/Application Support/terranoodle/config.yml`
- **Windows**: `%AppData%/terranoodle/config.yml`

### Merge order

Global config is read first, then project config. Project config settings take precedence over global config.

### Rule config

Rules can be configured using short form or long form with options:

```yaml
lint:
  rules:
    # Short form (enable/disable)
    missing-required: true
    extra-inputs: false

    # Long form with options
    source-ref-semver:
      enabled: true
      sha: warn
      allow:
        - "jae/*"
```

### Severity

Rules produce errors or warnings. The default severity is `warn`. Override the severity per rule:

```yaml
lint:
  rules:
    missing-required:
      enabled: true
      severity: error
```

### Exclude directories

Skip directories by name during linting:

```yaml
lint:
  exclude-dirs:
    - .terragrunt-cache
    - archived
```

### Path-based overrides

Apply different rule settings to paths matching glob patterns. Overrides are applied in order, with the last match winning:

```yaml
lint:
  overrides:
    - paths:
        - "legacy/*"
      rules:
        type-mismatch: false
    - paths:
        - "production/*"
      rules:
        missing-required:
          enabled: true
          severity: error
```

## Rules Summary

### Default rules

These rules are enabled by default:

| Rule | Description |
|------|-------------|
| [`extra-inputs`](#extra-inputs) | Flag inputs with no matching variable in the module |
| [`missing-required`](#missing-required) | Flag required variables with no default that aren't provided in inputs |
| [`source-ref-semver`](#source-ref-semver) | Flag non-semver refs in source URLs |
| [`type-mismatch`](#type-mismatch) | Flag inputs whose type doesn't match the variable constraint |

### Optional rules

These rules are disabled by default:

| Rule | Description |
|------|-------------|
| [`allowed-filenames`](#allowed-filenames) | Restrict `.tf` filenames to a preset or custom list |
| [`has-versions-tf`](#has-versions-tf) | Validate `versions.tf` exists with terraform block and provider declarations |
| [`missing-description`](#missing-description) | Flag variables and outputs missing descriptions |
| [`missing-include-expose`](#missing-include-expose) | Flag `include` blocks missing `expose = true` |
| [`no-tg-provider-blocks`](#no-tg-provider-blocks) | Flag `provider` blocks in terragrunt configs |
| [`non-snake-case`](#non-snake-case) | Flag non-snake_case variable and output names |
| [`optional-without-default`](#optional-without-default) | Flag `optional()` type annotations missing a default value |
| [`provider-constraint-style`](#provider-constraint-style) | Enforce consistent provider version constraint style |
| [`set-string-type`](#set-string-type) | Flag `set(string)` usage, suggest `list(string)` |
| [`source-protocol`](#source-protocol) | Enforce source URL protocol (https/ssh) |
| [`unused-variables`](#unused-variables) | Flag variables not referenced in any `.tf` file |

## Rule Reference

### allowed-filenames

Restricts `.tf` filenames to a preset list. Files not in the list are flagged.

**Options:**

| Option | Type | Description |
|--------|------|-------------|
| `preset` | string | `default` or `extended` (default: `default`) |
| `additional` | list of strings | Additional filenames to allow |

**Presets:**

- `default`: `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`
- `extended`: default + `providers.tf`, `locals.tf`, `data.tf`, `terraform.tf`

**Example — enable with default preset:**

```yaml
lint:
  rules:
    allowed-filenames: true
```

**Example — extended preset with additional files:**

```yaml
lint:
  rules:
    allowed-filenames:
      enabled: true
      preset: extended
      additional:
        - "custom.tf"
```

### extra-inputs

Flags inputs with no matching variable in the module.

**Options:**

| Option | Type | Description |
|--------|------|-------------|
| `allow` | list of strings | Glob patterns for inputs to allow (downgraded to warning) |

Glob patterns use Go's `filepath.Match` syntax.

**Example — basic enable:**

```yaml
lint:
  rules:
    extra-inputs: true
```

**Example — allow specific inputs:**

```yaml
lint:
  rules:
    extra-inputs:
      enabled: true
      allow:
        - "common_*"
        - "legacy_tags"
```

### has-versions-tf

Validates that module directories contain a `versions.tf` file with a `terraform` block and properly declared providers (source, version, no duplicates).

**Example:**

```yaml
lint:
  rules:
    has-versions-tf: true
```

### missing-description

Flags variables and outputs missing `description` attributes. Applies to `.tf` files in module directories.

**Example:**

```yaml
lint:
  rules:
    missing-description: true
```

### missing-include-expose

Flags `include` blocks in terragrunt configs missing `expose = true`.

**Options:**

| Option | Type | Description |
|--------|------|-------------|
| `exclude` | list of strings | Glob patterns for include labels to exclude from checks |

**Example — basic enable:**

```yaml
lint:
  rules:
    missing-include-expose: true
```

**Example — exclude specific include blocks:**

```yaml
lint:
  rules:
    missing-include-expose:
      enabled: true
      exclude:
        - "root"
        - "legacy/*"
```

### missing-required

Flags required variables with no default that aren't provided in inputs. Checks `.tfvars` files referenced in `extra_arguments` blocks.

**Example:**

```yaml
lint:
  rules:
    missing-required: true
```

### no-tg-provider-blocks

Flags `provider` blocks defined directly in terragrunt configs. Providers should be defined in modules or via `generate` blocks.

**Example:**

```yaml
lint:
  rules:
    no-tg-provider-blocks: true
```

### non-snake-case

Flags variable and output names that don't match `^[a-z][a-z0-9]*(_[a-z0-9]+)*$`. Applies to `.tf` files in module directories.

**Example:**

```yaml
lint:
  rules:
    non-snake-case: true
```

### optional-without-default

Flags `optional()` type annotations on variables missing a default value argument. Without a default, the attribute resolves to `null` when omitted.

**Example:**

```yaml
lint:
  rules:
    optional-without-default: true
```

### provider-constraint-style

Enforces consistent version constraint style across providers in `required_providers` blocks.

**Options:**

| Option | Type | Description |
|--------|------|-------------|
| `style` | string | `pessimistic`, `exact`, or `range` |
| `depth` | string | `major`, `minor`, or `patch` (only for pessimistic style) |

**Styles:**

- **pessimistic** — require `~>` operator
  - `depth: major` = `~> 5.0`
  - `depth: minor` = `~> 5.82`
  - `depth: patch` = `~> 5.82.1`
- **exact** — require `=` operator (e.g., `= 5.82.0`)
- **range** — require compound constraint with `,` (e.g., `>= 5.0, < 6.0`)

**Example — pessimistic with minor depth:**

```yaml
lint:
  rules:
    provider-constraint-style:
      enabled: true
      style: pessimistic
      depth: minor
```

**Example — exact version constraints:**

```yaml
lint:
  rules:
    provider-constraint-style:
      enabled: true
      style: exact
```

**Example — range constraints:**

```yaml
lint:
  rules:
    provider-constraint-style:
      enabled: true
      style: range
```

### set-string-type

Flags `set(string)` usage in variable types, suggests `list(string)`. Recurses into nested types like `object({tags = set(string)})`.

**Example:**

```yaml
lint:
  rules:
    set-string-type: true
```

### source-protocol

Enforces consistent protocol for module source URLs.

**Options:**

| Option | Type | Description |
|--------|------|-------------|
| `enforce` | string | `https`, `ssh`, or `any` (default: `any`) |

**Example — enforce HTTPS:**

```yaml
lint:
  rules:
    source-protocol:
      enabled: true
      enforce: https
```

**Example — enforce SSH:**

```yaml
lint:
  rules:
    source-protocol:
      enabled: true
      enforce: ssh
```

### source-ref-semver

Flags source URLs with non-semver refs. Classifies refs into three categories:

| Category | Detection | Default severity | Message |
|----------|-----------|-------------------|---------|
| semver | Parseable version (e.g., `v1.0.0`) | pass | — |
| SHA | 7-40 hex characters | error | `source pinned to commit SHA, use a semver tag` |
| branch/tag | Everything else | error | `source ref is not a semver version` |

**Options:**

| Option | Type | Description |
|--------|------|-------------|
| `sha` | string or bool | `error`, `warn`, or `true` (true = warn; default: `error`) |
| `allow` | list of strings | Glob patterns for branch/tag refs to allow (downgraded to warning); does NOT apply to SHAs |

**Example — basic enable:**

```yaml
lint:
  rules:
    source-ref-semver: true
```

**Example — allow feature branches:**

```yaml
lint:
  rules:
    source-ref-semver:
      enabled: true
      sha: warn
      allow:
        - "jae/*"
        - "feature/*"
```

**Example — downgrade SHA warnings:**

```yaml
lint:
  rules:
    source-ref-semver:
      enabled: true
      sha: warn
```

### type-mismatch

Flags inputs whose type doesn't match the variable constraint.

**Example:**

```yaml
lint:
  rules:
    type-mismatch: true
```

### unused-variables

Flags variables declared in `variables.tf` that are not referenced as `var.<name>` in any `.tf` file in the same module directory. Also checks references in `.tfvars` files referenced via `extra_arguments` blocks.

**Example:**

```yaml
lint:
  rules:
    unused-variables: true
```
