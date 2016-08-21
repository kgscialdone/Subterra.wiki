Subterra features an import system that allows you to use subroutines defined in other files. This is achieved by running the code in the file, then saving the module's subroutines under an import ID. The subroutines can then be accessed using both the corresponding import ID and the subroutine ID under which it is defined in the other file.

Example:
```
"import"0m ~Import "import.sbtr" under id 0
"import2"1m ~Import "import2.sbtr" under id 1

0;0. ~Call subroutine 0 from import 0
1;77. ~Call subroutine 77 from import 1
```

You can also import from inside a subroutine - the import will go out of scope when the subroutine finishes. This also allows for imported files to have their own imports - the calling context will have no access to anything imported in the called/imported context.

As of v1.3, Subterra also supports importing from Python files with the extension `.stpy`. These files _cannot_ be the main entry point of a program, but allow for creating more powerful imported modules than Subterra alone can handle. You can see `lib/math.stpy` for an example of how one of these files is put together.

Subterra also features a standard library in the `lib` folder of it's installation - on import, it will attempt to import relative to the executing program first, then check the standard library.

**Next Section: [[Language Reference]]**