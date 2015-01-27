## For the users

**`get <package-name>`**  
Will search all registered serves for `package-name` and download it into a temporary directory. 
It is accessible by `package-name` on this computer now.

**`build-dep <package-name>`**  
Will `install` all build dependencies of the package matching `package-name`.

**`build <package-name>`**  
Builds the package matching `package-name` using a script provided by the package, which usually consists of compiling and linking or building documents, into a temporary directory.  
upm will also allow prebuilt binaries and use those if they exist and match the platform.
Will run `build-dep` if necessary.

**`run <package-name>`**  
Will run the `build`'d package matching `package-name` if a program.

**`test <package-name>`**  
Will run a test provided by the `build`'d package matching `package-name`.

**`install <package-name>`**  
Will install the `build`'d package matching `package-name`.
Will also `test` the package if possible.

**`remove <package-name>`**  
Will remove the package matching `package-name`.

## For the packagers

**`pack <path>`**   
Will package the project at `path` and make it available to this computer.

**`unpack <package-name> <to>`**  
Will unpack the package matching `package-name` to `to`.