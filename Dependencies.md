When your project depends on another package, it simply means that you want upm to install that package into a folder (should follow a convention).  
If the package is global, its dependencies will also be installed globally if not specified otherwise.  

There are two kinds of dependencies: those which are required for your package to exist (e.g. when your scripts are python), and those which are required to run (e.g. `upm run`) your package (which is the usual understanding of a dependency).  