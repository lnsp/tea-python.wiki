# Data types

name     | description                   | example                     | version
-------- | ----------------------------- | --------------------------- | -------
integer  | integer number                | `123`                       | v0.0.3+
float    | floating-point number         | `13.45`                     | v0.0.3+
string   | string type (Unicode support) | `"hello, world"`            | v0.0.3+
boolean  | boolean data type             | `true`                      | -
function | function type                 | `func f(x) { return x^2; }` | -
list     | list type                     | `[1, 2, 3]`                 | -
map      | hashmap type                  | `{ "no": true }`            | -
null     | null type                     | `null`                      | v0.0.3+

# Keywords

keyword  | description               | example                           | version
-------- | ------------------------- | --------------------------------- | -------
`func`   | defines a function        | `func f(x) { ... }`               | -
`return` | instantly returns a value | `return 3;`                       | v0.0.3+
`if`     | if branch                 | `if (x > 0) y += 1;`              | v0.0.3+
`else`   | else branch               | `if (x > 0) y -= 1; else x += 1;` | v0.0.3+
`while`  | while loop                | `while (x != 0) {...}`            | -
`for`    | for loop                  | `for (init; cond; itr) {...}`     | -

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
1          | `(double bars)` | or                    | `false (double bars) true -> true` | -
1          | `^(bar)`        | xor                   | `false ^(bar) true-> true`         | -
2          | `==`            | equal                 | `a == b -> true`                   | -
2          | `!=`            | unequal               | `a != b -> false`                  | -
2          | `<`             | smaller than          | `a < b -> false`                   | -
2          | `>`             | larger than           | `a > b` -> false`                  | -
2          | `<=`            | smaller or equal      | `a <= b -> true`                   | -
2          | `>=`            | larger or equal       | `a >= b -> true`                   | -
3          | `%`             | modulo                | `11 % 3 -> 1`                      | -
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
