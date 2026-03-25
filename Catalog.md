# Catalog

Generate terragrunt stacks from catalog-driven templates.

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
