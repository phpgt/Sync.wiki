`GT\Sync\DirectorySync` synchronises files from one source directory into one destination directory.

The sync is one-way: the source is treated as the current state, and the destination is updated to match it.

## Constructing

```php
use GT\Sync\DirectorySync;

$sync = new DirectorySync(
	"asset",
	"www/asset"
);
```

The source directory must exist. The destination directory is created when `exec()` runs.

The constructor accepts an optional glob pattern:

```php
$sync = new DirectorySync(
	"script",
	"www/script",
	"**/*.js"
);
```

The default pattern is `**/*`, which matches all files under the source directory, recursively.

When a pattern is used, it limits which source files are copied and which destination files are deleted. Source files that do not match the pattern are left alone and are counted in the skipped list for that run.

> [!NOTE]
> The pattern uses an extended glob, sometimes known as a [globstar](https://www.gnu.org/software/bash/manual/html_node/Pattern-Matching.html), which is augments the inbuilt [`glob` function](https://www.php.net/manual/en/function.glob.php) of PHP, causing `**` to match patterns recursively.

## Executing

```php
$sync->exec();
```

During an exec, the library:

- creates the destination directory if needed
- deletes destination files that match the glob but no longer exist in the source
- removes empty destination directories that no longer exist in the source
- copies files that are missing or different
- skips files that already match or do not match the configured pattern

When a file is copied, the destination file's modification time is set to match the source file's modification time.

## Comparing files

By default, files are compared using `filemtime()`:

```php
$sync->exec(DirectorySync::COMPARE_FILEMTIME);
```

This compares file metadata, so it only notices changes when the file modification time changes. If the actual contents of the file is important, use hashes:

```php
$sync->exec(DirectorySync::COMPARE_HASH);
```

The same comparison setting can be passed to `check()`:

```php
if($sync->check(DirectorySync::COMPARE_HASH)) {
	echo "Already in sync", PHP_EOL;
}
```

## Operation lists

Each call to `exec()` clears the previous lists and fills them with paths from the current run:

```php
$copied = $sync->getCopiedFilesList();
$skipped = $sync->getSkippedFilesList();
$deleted = $sync->getDeletedFilesList();
```

The paths are relative to the source or destination root.

## Exceptions

`GT\Sync\SyncException` is thrown when:

- the source directory does not exist
- both comparison modes are requested at the same time

---

Next, move on to [[symbolic links]] to see how this package can create links instead of copying files.
