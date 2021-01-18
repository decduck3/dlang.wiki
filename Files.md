# Files
There are three things you can do with files:
 - Write to a file
 - Read to a file
 - Delete a file

## Writing to a file
To write to a file:
```
file write [filename] [value]
```
`[filename]` is the location of the file. If the file doesn't exist, this command creates it.  
`[value]` is the stuff to write (overwrite) in the file. It can be a string or a variable.  

## Reading a file
To read a file:
```
file read [filename] [variable]
```
`[filename]` is the location of the file.  
`[variable]` is the variable to write the result to.  
## Deleting a file
To delete a file:
```
file delete [filename]
```
`[filename]` the file to delete