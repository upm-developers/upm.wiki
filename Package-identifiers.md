Every time upm has to know about a package you provide it an **identifier**. The problem is, that, given one identifier, upm has to know which exact package you meant, which can be difficult if there are many packages.

## Identifiers for local packages
Local identifiers are easy. They are just a path to your package, either absolute or relative.  
If you have a relative path, begin your path with `./`.
If you have an absolute path, begin your path with `/` on Unix or `X:` on Windows (with X being the disk).

## Identifiers for global packages
Each package has a **group**, a **name**, and a **version**.  
An identifier consists of the name and optionally the group and/or version of the package.  
The syntax of an identifier is: `[<group>/]<name>[@<version>]`.


