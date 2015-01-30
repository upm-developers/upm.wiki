# UPM Server

The upm server don’t save the packages but the location and the important informations of a package:

1. Name
2. Versions
3. Multiple http-urls to download the packages
4. password to change the settings


## Save-String
The save string is used to save the information about a package in a file (for example after a crash and/or a server restart) or to send it to a server or upm client.

\<name>|{\<version1\>|\<version2\>|…}|\<hashPass\>

versions:
\<version-number\>{url1|url2|…}

Servers have a list of other servers. When the settings of a server changed, it connects to all the servers in the list and push the changes.
possible changes:

1. add server
2. remove server
3. add package
4. edit package
5. remove package


## Protocol Server-Server:

* addserver \<url\>
* removeserver \<url\>
* editpackage \<complete-save-string\> (also for adding)
* removepackage \<name\>

## Protocol UPM-Server

* search \<string (with spaces)\>  (returns '\<name1\>|\<name2\>|…’)
* getinfo \<name> (returns save-string (without password))
* editpackage \<complete-save-string\> (also for adding)