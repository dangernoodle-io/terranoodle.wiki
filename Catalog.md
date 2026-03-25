# Catalog

Generate terragrunt stacks from catalog-driven templates.

> **Inspired by Terragrunt** — The catalog concept builds on Terragrunt's [catalog](https://terragrunt.gruntwork.io/docs/features/catalog/) and [stack](https://terragrunt.gruntwork.io/docs/features/stacks/) features.
> Our infrastructure uses [implicit stacks](https://terragrunt.gruntwork.io/docs/features/stacks/#implicit-stacks), where Terragrunt's built-in stack generation wasn't a good fit. `terranoodle`'s catalog generate takes a template-driven approach: you define the stack structure in HCL and generate configs from a shared catalog of module definitions.

## catalog generate

Generate a terragrunt stack from a catalog template definition.

```
terranoodle catalog generate [flags]
```

| Flag | Short | Description |
|------|-------|-------------|
| `--template` | `-t` | Path to template definition HCL file (required) |
| `--catalog` | `-c` | Catalog source: local path or git URL (required) |
| `--output` | `-o` | Output directory (required) |
| `--dry-run` | | Preview generation without writing files |
| `--scaffold` | | Write scaffold stubs for unconfigured services |

## catalog scaffold

> Not yet implemented.

Generate a catalog structure from an existing terragrunt directory.
