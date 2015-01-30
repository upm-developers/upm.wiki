# UPM Server

The upm server doesn’t save the contents of the packages but the following information:

1. Names of the packages
2. Versions of the packages
3. Multiple http-urls for each version of each package for downloading
4. one password per package-name to change the settings of the package


## Package-Info
The package-info is used to save the information about a package in a file (for example after a crash and/or a server restart) or to send it to a server or upm client.

`<package-name>|{<version1>|<version2>|…}|<hashPass>`  

versions:  
`<version>{<url1>|<url2>|…}`

Servers have a list of other servers for interchanging all the information they have. When a information in a server is modified, it notifies all the servers in its list.

Possible modifications:

1. adding a server
2. removing a server
3. adding a package / introducing a new package-name
4. editing information of a package-name
5. removing a package-name


## Protocol Server-Server:

* `addserver <url>`
* `removeserver <url>`
* `editpackage <complete-save-string>` (also for adding)
* `removepackage <name>`

## Protocol Client-Server

* `search <string with spaces>`  (returns '&lt;name1&gt;|&lt;name2&gt;|…’)
* `getinfo <name>` (returns save-string (without password))
* `editpackage <complete-save-string>` (also for adding)
