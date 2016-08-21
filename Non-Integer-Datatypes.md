One of the main limitations of Subterra is that it only handles integers; however, there are two other datatypes involved, those being booleans and strings. However, these are only syntactic sugar. Anything that appears to use a boolean is actually using `0` as `false` and `not 0` as `true`, and strings are syntactic sugar for a bunch of decimal Unicode values and a length value. This allows for (relatively) convienent use of booleans and strings, but to the language, they're just integers.

Example:
```
"Hello world!" 
~ Resulting stack: [72,101,108,108,111,32,119,111,114,108,100,33,12]
                                                                ~ ^ the length of the string

~ A simple print function
0 { w [0>] {bct1-} $ }

"Hello world!"0# ~> prints "Hello world!"
```

**Next Section: [[Understanding Subroutines]]**