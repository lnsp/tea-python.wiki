**sequence** ::= (*statement*)*

**statement** ::= (var *declaration*); | *assignment*; | *expression*; | *while* | *for* | *if* | { *sequence* }

**declaration** ::= *identifier* (, *identifier*)* (: *type*)? = *expression*

**assignment** ::= *identifier* = *expression*

**while** ::= while (*expression*) { *sequence* }

**for** ::= for (*declaration*; *expression*; *expression*) { *sequence* }

**if** ::= if (*expression*) { *sequence* } ( else ( *if* | { *sequence* } ) )?

**expression** ::= *expression* *binop* *expression* | *unop* *expression* | *number* | *string* | *constant* | *identifier* | (*expression*)

**binop** ::= + | - | * | /

**unop** ::= - | +
