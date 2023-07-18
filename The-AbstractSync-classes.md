The functionality of this library comes from the `AbstractSync` implementations, of which there are currently two: `DirectorySync` and `SymlinkSync`.

The principle of any AbstractSync implementation is that there is always a `sourceDirectory` and a `destinationDirectory`.

## DirectorySync

The main functionality comes from the `DirectorySync` class, which is responsible for performing a filesystem sync between two directories.