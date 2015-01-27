**`get <package-identifier>`**  
Will search all registered servers for the **global** `package-identifier` and download it into a temporary directory. 
It is accessible by `package-identifier` on this computer now.

**`install-build-dep <package-identifier>`**  
Will `install` all build dependencies of the package matching `package-identifier`.

**`install-run-dep <package-identifier>`**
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

*Note: when the package is global, the install will be global, too, but not in the upm way, but the **global** global way.
(e.g. globally installed libraries can be used from outside of upm).  
Those kinds of installs usually go into default paths (like /usr/local on Unix).*

**`remove [(-l | --local)] <package-identifier>`**  
Will remove the package matching `package-identifier`.  
If the package is local, you have to specify `-l` or `--local`. After that, upm will check if the package *is* a upm package.

**`copy [(-f | --force)] <package-ident-from> <package-ident-to>`**  
Copies the package matching `package-ident-from` so that the second copy matches `package-ident-to`. If `package-ident-to` has a matching package, the command will only execute when either `-f` or `--force` is listed.

Use to make local packages global or copy packages between archives.

**`move [(-f | --force)] <package-ident-from> <package-ident-to>`**   
Moves the package matching `package-ident-from` so that it matches `package-ident-to`. If `package-ident-to` has a matching package, the command will only execute when either `-f` or `--force` is listed.

Same as `copy <package-ident-from> <package-ident-to>` and `remove <package-ident-from>`