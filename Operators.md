# Operators
## Standard operators

precedence | symbol          | description           | example                            | implemented
---------- | --------------- | --------------------- | ---------------------------------- | -----------
-          | `;`             | statement             | `2 + 3;`                           | v0.0.3+
-          | `{, }`          | block                 | `{ ... }`                          | v0.0.3+
0          | `=`             | assignment            | `a = 3 -> 3`                       | -
0          | `+=`            | assignment (add)      | `a += 3 -> 6`                      | -
0          | `-=`            | assignment (subtract) | `a -= 3 -> 0`                      | -
0          | `*=`            | assignment (multiply) | `a *= 3 -> 9`                      | -
0          | `/=`            | assignment (divide)   | `a /= 3 -> 1`                      | -
0          | `%=`            | assignment (modulo)   | `a %= 3 -> 0`                      | -
0          | `^=`            | assignment (power)    | `a ^= 3 -> 27`                     | -
1          | `&&`            | and                   | `true && false -> false`           | -
1          | &#124;&#124;    | or                    | `false `&#124;&#124;` true -> true` | -
1          | `^`&#124;        | xor                   | `false ^`&#124;` true-> true`         | -
2          | `==`            | equal                 | `a == b -> true`                   | -
2          | `!=`            | unequal               | `a != b -> false`                  | -
2          | `<`             | smaller than          | `a < b -> false`                   | -
2          | `>`             | larger than           | `a > b -> false`                  | -
2          | `<=`            | smaller or equal      | `a <= b -> true`                   | -
2          | `>=`            | larger or equal       | `a >= b -> true`                   | -
3          | `%`             | modulo                | `11 % 3 -> 1`                      | -
4          | `:`            | type                  | `(a + b): int`                     | v0.0.3+
4          | `+`             | add                   | `3 + 4 -> 7`                       | v0.0.3+
4          | `-`             | subtract              | `4 - 3 -> 1`                       | v0.0.3+
5          | `*`             | multiply              | `4 * 3 -> 12`                      | -
5          | `*`             | divide                | `12 / 3 -> 4`                      | -
6          | `^`             | power                 | `2^4 -> 16`                        | -
7          | `+ (unary)`     | sign (positive)       | `+(12) -> 12`                      | -
7          | `- (unary)`     | sign (negative)       | `-(12) -> -12`                     | -
7          | `! (unary)`     | inverse               | `!true -> false`                   | -
8          | `,`             | seperator             | `f(a, b)`                          | -
9          | `(, )`          | group / call          | `(2 - 1) * 3 -> 3`                 | v0.0.3+

## Other operators

precedence | symbol | description      | example                     | version
---------- | ------ | ---------------- | --------------------------- | -------
7          | `~`    | reverse (string) | `~"desrever" -> "reversed"` | -
8          | `[, ]` | index (string)   | `"hello"[1] -> "e"`         | -
