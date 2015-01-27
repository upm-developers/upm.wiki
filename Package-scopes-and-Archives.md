## Global packages
Global packages are always stored in Archives.  
Those archives are essentially locations where packages can go, but are maintained by upm and not viewable through upm. Thus, you can not view global packages directly but only reference them. 
 
### Default archive  
Every installation of upm comes with an archive, so you already got one (If you installed upm (which is not possible now since it does not exist yet) anyways...)! It is called the *default archive*, it's the archive that exists with every installation of upm.
The default archive is special: The installation of packages in this archive will (usually) occur in default paths (e.g. /usr/local/ on Unix) so that they can be used directly.
Packages in Archives can't be viewed using upm and can be compressed.

### Subarchives
You can structure your archive with subarchives. You don't create them explicitly but just use them when you `copy` or `move` packages. 

## Local packages
Local packages are maintained by you, thus you can edit them and move them just as you like. You can still call most upm commands on local packages. However, if you want to distribute them, you have to copy them to an archive.