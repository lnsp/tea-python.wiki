**sequence** ::= (*statement*)*

**statement** ::= *declaration* | *assignment* | *expression*

**declaration** ::= var *identifier*(: *type*)? = *expression*

**assignment** ::= *identifier* = *expression*

**expression** ::= *expression* *binop* *expression* | *unop* *expression* | *number* | *string* | *identifier* | (*expression*)

**binop** ::= + | - | * | /

**unop** ::= - | +
