## For the users

**`get <package-identifier>`**  
Will search all registered servers for the **global** `package-identifier` and download it into a temporary directory. 
It is accessible by `package-identifier` on this computer now.

**`build-dep <package-identifier>`**  
Will `install` all build dependencies of the package matching `package-identifier`.

**`run-dep <package-identifier>`**
Will `install` all runtime dependencies of the package matching `package-identifier`.

**`build <package-identifier>`**  
Builds the package matching `package-identifier` using a script provided by the package, which usually consists of compiling and linking or building documents.  
upm will also allow prebuilt binaries and use those if they exist and match the platform.
Will run `build-dep` beforehand and `run-dep` afterwards if necessary.

**`run <package-identifier>`**  
Will run the `build`'d package matching `package-identifier` if a program.

**`test <package-identifier>`**  
Will run a test provided by the `build`'d package matching `package-identifier`.

**`install <package-identifier>`**  
Will run the install script of the `build`'d package matching `package-identifier`.
Will also `test` the package if possible.

*Note: when the package is global, the install will be global, too, but not in the upm way, but the *global* global way.
(e.g. globally installed libraries can be used from outside of upm)*

**`remove [(-l | --local)] <package-identifier>`**  
Will remove the package matching `package-identifier`.  
If the package is local, upm will check if the package *is* a upm package, and after that,
if neither of -l or --local is given, it will ask if you *really* want to do that.

## For the packagers

**`pack <package-ident>`**   
Will package the project at the *local* `package-ident` and make it available to this computer.

**`unpack <package-identifier> <to>`**  
Will unpack the package matching the *global* `package-identifier` to `to`.