Commands
--------

**`run <package-identifier>`**  

Will run the package matching `package-identifier` if a program.  
Runs `build` if necessary.

***

**`install [--no-get] <package-identifier> [<path>]`**  

Copies the built files to `<path>`, if none is given, to the default paths.  
TODO: default paths might depend on the language of the package. When which default path and why?  
Where built files are the contents of the build directory specified by the meta file (`<package-path>/build` by default).
Will also `test` the package if possible.
Will `get` if the package is not found on your computer unless `--no-get` is specified.

**`uninstall <package-identifier>`**
Uninstalls package. Exact strategy unclear in the moment (TODO).  
Problems:
  - you have to associate an install directory with each package when it is installed globally, is this ok?
  - may lead to confusion with `remove`. How about `remove` will always `uninstall` by itself (->remove explicit command)
  - got to remember which files got installed. what if files where removed and now new files are there in place of them? theyll be deleted though not installed by package. -> you can't control that.
=> HOW ABOUT NOT HAVING GLOBAL INSTALLS AT ALL SINCE THEY ARE OUTSIDE OF UPM'S FULL CONTROL
-> Problem: no default location. :(

***

**`server add <server>`**
Adds a server to the registered servers.

***

**`server remove <server>`**
Removes a server to the registered servers.

***

**`server list`**
Lists all registered servers.

***

**`search [--first | --one] [--all] [<servers>] <package-identifier>`**

Search the given servers or all registered servers (if no server is given) for the global `package-identifier` and print all matching packages.  
If `--first` is given, it will only print the first matching packages.  
If `--one` is given, it will fail if there is not exactly one matching package.  
Unless `--all` is given, it will print only the highest version for each package name.  

***

**`get [pass to _search_] <package-identifier>`**  

`search`es for the package and `copy`s the result.

Fails if no package is returned by `search` and lets you choose if multiple packages are returned.

***

**`remove [(-l | --local)] <package-identifier>`**  

Removes the package matching `package-identifier`.  
Will fail if package is local but neither of `-l` or `--local` is given.  
Will fail if package is global but `-l` or `--local` is given.  
After that, upm will check if the package *is* a upm package using `verify`.

***

**`link <package-ident-from> [<package-ident-from2> [...]] <package-ident-to>`**  
Creates a package `<package-ident-to>`, which acts like a normal package but links to one or more packages.

***

**`build <package-identifier>`**  

Builds the package matching `package-identifier` using the build script provided by the package, which usually consists of compiling and linking or building documents.  
upm will also allow prebuilt binaries and use those if they exist and match the platform.
Runs `install-run-dep` afterwards if necessary.
Runs `verify` beforehand.  
`load`s if no meta file exists.

***

**`clean <package-identifier>`**

Deletes the build directory of the package.

Use before publishing if you don't want prebuilt packages.

***

**`test <package-identifier>`**  

Runs the test script of the package matching `package-identifier`.  
Returns whether the package has been built properly and whether it is able to run.  
If no test script is given, it succeeds.

***

**`verify <package-identifier>`**  

Tests whether this is a valid package. In other words, whether you can call any command on this package (not to confuse with `test`, which tests if a package is runnable).  
Additionally, it runs the verify script of the package, if it exists.  
`load`s if no meta file exists.

***

**`copy [(-f | --force)] <package-ident-from> <package-ident-to>`**  

Copies the package matching `package-ident-from` so that the second copy matches `package-ident-to`.  
If `package-ident-to` has a matching package, the command will only execute when either `-f` or `--force` is listed.
If `package-ident-to` is not complete, the omitted information will be taken by `package-ident-from`.  
For example: `copy gcc@4.8 @4.9` will copy to `gcc@4.9`  
Will `load` the new package at `<package-ident-to>` e.g. the newly created package.

Use to make local packages global or copy packages between archives.  
For example: `copy clang ./` will copy clang to `./clang`, e.g. right in front of you :smile:.

***

**`download ...`**  
Does the same as `copy` but ensures that the package will be copied from a foreign server to this computer.

***

**`upload ...`**  
Does the same as `copy` but ensures that the package will be copied from this computer to a foreign server.


***

**`move [(-f | --force)] <package-ident-from> <package-ident-to>`**  
 
Same effect as `copy` and `remove [--local] <package-ident-from>` afterwards.

***

**`load <package-identifier>`**  

Will run the main script of the package matching `package-identifier`, if any.  
That means it updates the meta data of the package.

***

**`install-pkg-dep <package-identifier>`**  

Will `install` all package dependencies of the package matching `package-identifier` to their respective directories.

***

**`install-run-dep <package-identifier>`**

Will `install` all runtime dependencies of the package matching `package-identifier`  to their respective directories.

***