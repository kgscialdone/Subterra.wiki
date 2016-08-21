The `math` module adds subroutines for some more complex mathematical functions.

Every subroutine has a non-destructive version as well, that leaves the existing stack intact - simply add 1 to the ID. The only exception is the `pow` function (ID 8).

| Subroutine ID | Input | Description |
| --- | --- | --- |
| 0 | List size, list | Sums all values in the list. |
| 2 | List size, list | Differences all values in the list. `[a,b,c]` -> `a-b-c` |
| 4 | List size, list | Multiplies all values in the list. |
| 6 | List size, list | Divides all values in the list. `[a,b,c]` -> `a/(b/c)` |
| 8 | Exponent, base | Exponentiation function. `[a,b]` -> `a^b` |