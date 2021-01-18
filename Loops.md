# Loops
Loops are used when you want to do the same thing multiple times

## Creating a loop
To create a loop, use the loop command:
```
loop [times] [lines to run]
```
`[times]` can be a variable or a number, and it is how many times to run the selected lines.  
`[lines to run]` is a number, and it is how many lines *after* the command to run.  

## Examples
```
var x = 0
loop 100 1
maths + x 1 x
```
In this example, it runs the line `maths + x 1 x` 100 times, making the value of `x` to go up each time