The package installs a command line script at `vendor/bin/sync`.

It uses the same `DirectorySync` and `SymlinkSync` classes that we can use from PHP.

## Copy files

```bash
vendor/bin/sync asset www/asset
```

The command prints a short summary:

```text
Copied 3, skipped 12, deleted 1.
```

## Filter by pattern

Use `--pattern` or `-p` to copy only matching files:

```bash
vendor/bin/sync script www/script --pattern "**/*.js"
```

The pattern is matched relative to the source directory.

## Create a symbolic link

Use `--symlink` or `-l` to create a symbolic link instead of copying files:

```bash
vendor/bin/sync data/upload www/data/upload --symlink
```

When a link is created, the command prints the number of linked directories, linked files, skipped links and failed links.

## Silence output

Use `--silent` or `-s` when the command should not print its summary:

```bash
vendor/bin/sync asset www/asset --silent
```

## About `--delete`

The command currently accepts `--delete` or `-d`, but deletion is already part of normal directory sync behaviour. Destination files that match the configured pattern and no longer exist in the source are deleted during a directory sync.

## Use from WebEngine

WebEngine includes `phpgt/sync` so its build system can copy client-side assets into `www/`.

In a WebEngine project, we usually do not call `vendor/bin/sync` by hand. Instead, `gt build` reads `build.json`, and the default WebEngine build configuration uses commands like:

```ini
[asset/**/*]
name=Publish static assets
require=vendor/bin/sync ^1.3
execute=vendor/bin/sync ./asset ./www/asset --symlink
```

The command still works the same way. WebEngine is just deciding when to run it.
