Every time upm has to know about a package you provide it an **identifier**. The problem is, that, given one identifier, upm has to know which exact package you meant, which can be difficult if there are many packages.

## Identifiers for local packages
Local identifiers are easy. They are just a path to your package, either absolute or relative.  
If you have a relative path, begin your path with `./`.
If you have an absolute path, begin your path with `/` on Unix or `X:` on Windows (with X being the disk).

## Identifiers for global packages
Each package has a **group**, a **name**, and a **version**.  
An identifier consists of the name and optionally the group and/or version of the package.  
There are full identifiers, which match with exactly one or no package.  
If you leave out some information, multiple package can fit to the identifier (or, depending on the command, the information will be inferred).  
The syntax of an identifier is: `[<group>/]<name>[<op><version>]`.  

## Versions
Where op can be:  
 * `@` - matches the exact version
 * `>` - matches versions above, excluding denoted version
 * `>=` - matches version above, including denoted version
 * `<` - matches versions below, excluding denoted version
 * `<=` - matches version below, including denoted version  

The version has to be a list separated by dots, where each element is a sequence of numbers and letters, and optionally followed by a hyphen with a text (the "**hyphen text**" following.
Right: `12.5.a`, `12`, `A.1.0`, `1.2.b-debug`  

`?` acts as a single character wildcard, whereas `*` acts as a greedy wildcard.  
If no hyphen is specified, any hyphen-text will pass through the identifier.  
If no hyphen-text is specified but there is a hyphen (as in `3.0-`), then only packages without hyphen text will pass. (E.g. `cmake@3.1.1-debug` will not pass through `cmake@3.1.1-` but `cmake@3.1.1`)

