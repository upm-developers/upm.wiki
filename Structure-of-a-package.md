upm will let you decide how you want to structure your package, it makes as few restrictions as possible.  
However, it somehow *has* to read your package, so here are the rules you can't change:  
  1. Create a file called `.upm-package-meta` in the root of your package.  

The file only consists of key-value-bindings:  
```
key: value  
key2: value
```  

## Values
The types of values the key can have are:
 * **Strings** - Example: `key: string with spaces without quotes`
 * **Lists** - Example: `key: this is one element, this another`

## Platforms
You can set the `platform` key to a list of `Windows`, `Unix` and `Mac` to enable the following bindings only for the given platform[s]. 

## keys
These are the possible keys (keys without default values must be provided):
 * `name` - The name of the package, should be unique
 * `version` *(default: v0.0.0)* - The version of the package
 * `description` *(default: no description)* - Short description of the package
 * `build` *(default: scripts/build.\*)*  
The path to the script to be invoked on `upm build`. Gets two arguments: the package path, the destination path. **The script must only output to the destination path rather than altering the package path**
 * `install` *(default: scripts/install.\*)* 
 The path to the script to be invoked on `upm install`. Gets two arguments: the package path, the destination path. **The script must only output to the destination path rather than altering the package path**
 * `test-result` *(default: scripts/test-result)*
 * `test` *(default: scripts/test.\*)*  
Invoked on `upm test`. Return `0` on success, anything else on failure. Write into file given by the key `test-result` to return a message.
 * `run` *(default: scripts/run.\*)*  
 Makes package runnable if it exists. If it does not exists, this package is treated as a library. Is invoked on `upm run`, gets installation path as argument.
 * `dep.build` *(default: )* - List of identifiers of packages this package depends on while building
 * `dep.run` *(default: )* - List of identifiers of packages this package depends on while running

## Subpackages
Packages inside a package will only be used by upm when referenced to directly.
