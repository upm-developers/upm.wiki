## Location
There are three different "scopes" of a package:
 * local
 * global
 * external

You know where your local package is. You put it there. It's just a directory.  
Global packages, however, are maintained by upm, and are put into [Archives](https://github.com/m-bra/upm/wiki/Archives).
External packages are global packages which are not in the default Archive.

## Identifiers for global packages
When you want to tell upm that it should operate on a global package you give it an **identifier**. However, upm has to make sure there is exactly one package that matches the identifier. This is important because there can be many packages at global scope. That's why there are some rules concerning this.

Each package has an **owner**, a **name**, and a **version**.  
An identifier consists of the name and optionally the owner and/or version of the package.  
The syntax of an identifier is: `[<owner>/]name[@<version>]`.

#### Local identifiers
If you want upm to use a local package, use a local identifier. It is essentially just the path to your package, but it always has to start with `./` (if it is relative to your working directory) or `/` (Unix) or `X:` (Windows) so that upm knows that a local package follows.  
Syntax: `(./ | / | <X>:)<path-to-local-package>`


