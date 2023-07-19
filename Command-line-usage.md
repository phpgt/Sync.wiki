This library exposes the sync functionality as a Command Line utility, using [PHP.Gt/Cli][cli].

When you _require_ this library using Composer, the command link utility will be placed in your project's `vendor/bin` directory. Run the command in the terminal by executing `vendor/bin/sync`.

Usage: `sync source destination [--pattern|-p PATTERN] [--symlink|-l] [--silent|-s] [--delete|-d]`

The following command line flags options are available:

- `--pattern` / `-p`
- `--symlink` / `-l`
- `--silent` / `-s`
- `--delete` / `-d`

An example usage to sync all SVG files within `asset/icon` to `www/static/asset/icon`:

```bash
vendor/bin/sync asset/icon www/static/asset/icon --pattern "**/*.svg"
```

[cli]: https://www.php.gt/cli