The `print` module adds various output utilities.

Every subroutine has a non-destructive version as well, that leaves the existing stack intact - simply add 1 to the ID.

| Subroutine ID | Input | Description |
| --- | --- | --- |
| 0 | String | Prints the given string. |
| 2 | String | Prints the given string with an added newline (`\n`) on the end. |
| 4 | Entire stack | Prints every value in the stack as an int. |
| 6 | Entire stack | Prints every value in the stack as a character. |