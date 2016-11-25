**sequence** ::= (*statement*)*

**statement** ::= *declaration*; | *assignment*; | *expression*; | *while*

**declaration** ::= var *identifier*(: *type*)? = *expression*

**assignment** ::= *identifier* = *expression*

**while** ::= while (*expression*) { *sequence* }

**expression** ::= *expression* *binop* *expression* | *unop* *expression* | *number* | *string* | *identifier* | (*expression*)

**binop** ::= + | - | * | /

**unop** ::= - | +
