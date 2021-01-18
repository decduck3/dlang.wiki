# Utilities
## Getting command-line arguments
Getting extra command-line arguments, use the `args` command:
```
args [index] [variable]
```  
`[index]` is the index of the argument, starting from the end of the filename. e.g. `dlang C:/script.dlang ARG0 ARG1`
`[variable]` is the name of the variable to save the result to.
## Maths
To do maths on a variable, use the `math` or `maths` command:
```
maths [operation] [number1] [number2] [variable]
```  
`[operation]` can either be:
 - "*" to do multiplication
 - "/" to do division
 - "+" to do addition
 - "-" to do subtraction  

`[number1]` and `[number2]` can be numbers to variables, used in the equation.  
`[variable]` is the name of the variable to save the result to.  
