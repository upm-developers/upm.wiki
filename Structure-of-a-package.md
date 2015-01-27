upm will let you decide how you want to structure your package, it makes as few restrictions as possible.  
However, it somehow *has* to read your package, so you have to do **one of these**:  
  1. Create a script called `.upm-package-load.*` in the root of your package. **OR**:
  2. Create a config file called `.upm-package-meta`

## `.upm-package-meta` file
This file contains information about this package and its structure

For every line there is one key-value-binding of the form:  
`key: value`

## The main script
TODO: when is it invoked? on `upm move`?

The `.upm-package-load.*` is the main script. It is used to dynamically generate the `.upm-package-meta` file.

Before calling the main script, upm will put some predefined values into the file which the main script can use. The main script must put everything it wants to pass to upm to this file.

## No main script
If there is no main script, upm just uses `.upm-package-meta` as it is.

## Keys written by upm
These keys will be put into `.upm-package-meta` before calling the main script:
 * `platform`: either `Windows`, `Unix` or `Mac` according to the platform the package is loaded in.
 * `package-path`: the path to the package

## Keys read by upm
 * `name` *(default: name of package directory)*
The name of the package, should be unique.  

***

 * `version` *(default: `v0.0.0`)*   
The version of the package  

***

 * `description` *(default: `no description`)*  
Short description of the package  

***

 * `build-dir` *(default: `build`)  
Destination directory of the build   
_**WARNING** do not set this to the project root, since upm may delete the build directory i.e. the package itself! (that's why upm might forbid doing that)_

***

 * `build` *(default: `scripts/build.*`)*  
The path to the script to be invoked on `upm build`. Gets two arguments: the package path, the destination path. **The script must only output to the destination path rather than altering the package path**

***

 * `install` *(default: `scripts/install.*`)* 
 The path to the script to be invoked on `upm install`. Gets two arguments: the package path, the destination path. **The script must only output to the destination path rather than altering the package path**

***

 * `install-dir` *(default: `install/`)*

***

 * `force-install-dir` *(default: `off`)*
Set to `yes`, `on` or `true` if the package should always be installed in the directory given by `install-dir`, even if it is in the default archive. Something else otherwise.

***

 * `test-result` *(default: `scripts/test-result`)*

***

 * `test` *(default: `scripts/test.*`)*  
Invoked on `upm test`. Return `0` on success, anything else on failure. Write into file given by the key `test-result` to return a message.

***

 * `run` *(default: `scripts/run.*`)*  
 Makes package runnable if it exists. If it does not exists, this package is treated as a library. Is invoked on `upm run`, gets installation path as argument.

***

 * `dep.build` *(default: ` `)* - List of identifiers of packages this package depends on while building

***

 * `dep.run` *(default: ` `)* - List of identifiers of packages this package depends on while running

***


## Subpackages
Packages inside a package will only be used by upm when referenced to directly.
