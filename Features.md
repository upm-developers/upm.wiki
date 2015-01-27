## For the users

### Building
Command: `build`

The building process will prepare the code and spit out a library or program.
upm will also allow prebuilt binaries and use those if they exist (and match the platform).
If the package does not exist, it will be `get`'d.
If the package is packaged, it will be unpacked.
Will run `dep` if necessary.

### Dependencies
Command: `dep`

Will `install` all dependencies to their respective directories.
These can be specified by the package or will be put into `dep/<package-name>`.

### Testing
Command: `test`

Will test if the project was built successfully.
If the project has not been `build`'d yet, it will be done beforehand.

### Getting
Command: `get`

Will copy a package to a location (given by parameter or working directory) from another directory on your computer or from a server.

### Installing
Command: `install`

Will install a built package in a specific location or globally.
If the package has not been `build`'d, it will be built.
The unpacked package can be `remove`d afterwards.

### Uninstalling
Command: `uninstall`

Will uninstall an `install`'d package.

### Removing
Command: `remove`

Will safely remove a package (whether it is packaged or not).
Will only remove the result of `get` or `unpack`

## For the packagers

### Packaging
Command: `pack`

Will compress the project to a handy file.

### Unpacking
Command: `unpack`

Will unpack a package (Doh!).