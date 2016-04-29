# Operators
## Standard operators

precedence | symbol                    | description           | example                                      | implemented | runtime id
---------- | ------------------------- | --------------------- | -------------------------------------------- | ----------- | ----------
n/a        | `;`                       | statement             | `2 + 3;`                                     | v0.0.4+     | n/a
n/a        | `{, }`                    | block                 | `{ ... }`                                    | v0.0.4+     | n/a
0          | `=`                       | assignment            | `a = 3 -> 3`                                 | v0.0.4+           | `asgn`
0          | `+=`                      | assignment (add)      | `a += 3 -> 6`                                | -           | `asgn_add`
0          | `-=`                      | assignment (subtract) | `a -= 3 -> 0`                                | -           | `asgn_sub`
0          | `*=`                      | assignment (multiply) | `a *= 3 -> 9`                                | -           | `asgn_mul`
0          | `/=`                      | assignment (divide)   | `a /= 3 -> 1`                                | -           | `asgn_div`
0          | `%=`                      | assignment (modulo)   | `a %= 3 -> 0`                                | -           | `asgn_mod`
0          | `^=`                      | assignment (power)    | `a ^= 3 -> 27`                               | -           | `asgn_pow`
1          | `&&`                      | and                   | `true && false -> false`                     | v0.0.5+           | `and`
1          | <code>&#124;&#124;</code> | or                    | <code>false &#124;&#124; true -> true</code> | v0.0.5+           | `or`
1          | <code>^&#124;</code>      | xor                   | <code>false ^&#124; true-> true</code>       | v0.0.5+           | `xor`
2          | `==`                      | equal                 | `a == b -> true`                             | v0.0.4+           | `equ`
2          | `!=`                      | unequal               | `a != b -> false`                            | v0.0.5+           | `neq`
2          | `<`                       | smaller than          | `a < b -> false`                             | v0.0.5+           | `sm`
2          | `>`                       | larger than           | `a > b -> false`                             | v0.0.5+           | `lg`
2          | `<=`                      | smaller or equal      | `a <= b -> true`                             | v0.0.5+           | `sme`
2          | `>=`                      | larger or equal       | `a >= b -> true`                             | v0.0.5+           | `lge`
3          | `%`                       | modulo                | `11 % 3 -> 1`                                | v0.0.5+           | `mod`
4          | `:`                       | type                  | `(a + b): int`                               | v0.0.4+     | n/a
4          | `+`                       | add                   | `3 + 4 -> 7`                                 | v0.0.4+     | `add`
4          | `-`                       | subtract              | `4 - 3 -> 1`                                 | v0.0.4+     | `sub`
5          | `*`                       | multiply              | `4 * 3 -> 12`                                | v0.0.4+           | `mul`
5          | `*`                       | divide                | `12 / 3 -> 4`                                | v0.0.4+           | `div`
6          | `^`                       | power                 | `2^4 -> 16`                                  | v0.0.5+           | `pow`
7          | `+ (unary)`               | sign (positive)       | `+(12) -> 12`                                | v0.0.5+           | `un_pl`
7          | `- (unary)`               | sign (negative)       | `-(12) -> -12`                               | v0.0.5+           | `un_mi`
7          | `! (unary)`               | inverse               | `!true -> false`                             | v0.0.5+           | `un_inv`
8          | `,`                       | seperator             | `f(a, b)`                                    | v0.0.5+           | n/a
9          | `(, )`                    | group / call          | `(2 - 1) * 3 -> 3`                           | v0.0.4+     | n/a

## Other operators

precedence | symbol | description      | example                     | implemented | runtime id
---------- | ------ | ---------------- | --------------------------- | ----------- | ----------
7          | `~`    | reverse (string) | `~"desrever" -> "reversed"` | -           | `rev`
8          | `[, ]` | index (string)   | `"hello"[1] -> "e"`         | -           | `idx`
