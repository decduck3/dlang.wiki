# Checks
To check if two things are the same, use the check command:
```
check [value1] [value2] [lines to run]
```
`[value1]` and `[value2]` are either variables or strings, and are checked against each other.  
`[lines to run]` are the number of lines (after the command), to run if the two values match each other

## Example
```
var x = 10
check x 10 1
print Same!
```
will print `Same!`, because `x` and `10` are the same