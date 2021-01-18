# Strings 
There are a few operations you can do on strings.
## Replacing
To replace a string in a string, use the replace command:
```
string replace [variable] [string1] [key] [value]
```
`[variable]` is the name of the variable to write the result to.  
`[string1]` is the source string (the one things are replaced in).  
`[key]` is the string to replace.  
`[value]` is what to replace `[key]` with.  
## Appending
To append a string to another, use the append command:
```
string append [variable] [string1] [string2] [string3] ...
```
`[variable]` is the the variable to write the result to.  
The rest of the arguments are either strings or variable to attach together.  
### Example:
```
var name = Bob
var result = ;
string append result Hello, name
print result
```
This will print: `Hello, Bob`