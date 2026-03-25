# Config

Manage `terranoodle` configuration.

## config get

Get the effective value for a config key.

```
terranoodle config get <key>
```

Keys use dot-path notation: `lint.rules.<name>`, `lint.exclude-dirs`.

## config set

Set a config value.

```
terranoodle config set <key> <value>
```

| Flag | Description |
|------|-------------|
| `--global` | Write to global config instead of project config |

By default, writes to `.terranoodle.yml` in the current directory. With `--global`, writes to the platform-specific global config:

- Linux: `$XDG_CONFIG_HOME/terranoodle/config.yml` or `~/.config/terranoodle/config.yml`
- macOS: `~/Library/Application Support/terranoodle/config.yml`
- Windows: `%AppData%/terranoodle/config.yml`

## config list

Show the effective merged configuration (global + project).

```
terranoodle config list
```

## config init

Create a `.terranoodle.yml` in the current directory with default settings. Errors if the file already exists.

```
terranoodle config init
```
