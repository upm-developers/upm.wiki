upm will let you decide how you want to structure your package, it makes as few restrictions as possible.  
However, it somehow *has* to read your package, so you have to do at least one of these:  
  1. Create a script called `.upm-package-load.*` in the root of your package.  
  2. Create a config file called `.upm-package-meta`
You can leave out the dot if you want.

## The meta file
The meta file (`.upm-package-meta`) contains information about the package its located in and its structure

It has a very basic syntax:  
For every line there is one key-value-binding of the form:  
`key: value`

## The main script
TODO: when is it invoked? on `upm move`?

The `.upm-package-load.*` is the main script. It is used to dynamically generate the meta file .

Before calling the main script, upm will read everything you have already put there. upm will then put some predefined values into the file which the main script can use. Then the main script is called which can put some bindings in the meta file.

## No main script
If there is no main script, upm just uses the meta file as it is.

## Keys written by upm
These keys will be put into the meta file before calling the main script:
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

 * `dep.package` *(default: ` `)*   
List of identifiers of packages this package depends on for existing as package.

For Example:  
When your build script is python and your main script is perl, you want to add both to dep.package

***

 * `dep.run` *(default: ` `)*  
List of identifiers of packages this package depends on for running.

For Example:
When your build dynamically links to libzip, you want to add it to dep.run since you only need it for running.

***

## Script interpreters
You can use any type of script you want (let it be perl, python, bash, windows batch (bad decision))...
Thats why scripts have the ending `.*` in the docs.  
To enable upm to call the scripts, add a shebang (or hashbang) line to your script on unix or associate the file type with the script interpreter.  
And don't forget to add your script interpreters to your [package dependencies](https://github.com/m-bra/upm/wiki/Structure-of-a-package#keys-read-by-upm)!

## Subpackages
Packages inside a package will only be used by upm when referenced to directly.
