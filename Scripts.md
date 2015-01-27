You can use any type of script you want (let it be perl, python, bash, windows batch (bad decision))...
Thats why scripts have the ending `.*` in the docs.  
To enable upm to call the scripts, add a shebang (or hashbang) line to your script on unix or associate the file type with the script interpreter.  
And don't forget to add your script interpreters to your [package dependencies](https://github.com/m-bra/upm/wiki/Structure-of-a-package#keys-read-by-upm)!