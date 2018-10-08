The following describes the grammar of the language that is under development.  Note that the grammar is expressed in an LL(1) parsable form.

```text
module
    : declaration*
    ;

declaration
    : 'typealias' UpperID '=' type
    | 'type' UpperID LowerID* '=' typeConstructor ( '|' typeConstructor )*
    | LowerID ':' type
    | LowerID+ '=' expression
    | LowerID+ ( '|' expression '=' expression)+
    ;

typeConstructor
    : UpperID ( {notStartOfLine()}? type) *
    ;

expression
    : 'case' expression 'of' caseItem+
    | expression op=('*' | '/') expression
    | expression op=('+' | '-') expression
    | expression op=('==' | '!=' | '<=' | '<' | '>=' | '>') expression
    | expression op='&&' expression
    | expression op='||' expression
    | '\\' LowerID+ '->' expression
    | 'if' expression 'then' expression 'else' expression
    | term ( term )*
    ;

caseItem
    : pattern '->' expression
    ;

term
    : '(' expression ')'
    | ConstantInt
    | 'True'
    | 'False'
    | ConstantString
    | '!' expression
    | LowerID
    | UpperID
    | '(' ')'
    ;

pattern
    : ConstantInt
    | 'True'
    | 'False'
    | ConstantString
    | '(' ')'
    | LowerID
    | UpperID pattern*
    | '(' pattern ')'
    ;

type
    : LowerID
    | UpperID
    | '(' typeArgument ')'
    | type '->' type
    | '(' ')'
    ;

typeArgument
    : UpperID ( type )*
    | type
    ;

LowerID
    : [a-z][a-zA-Z0-9_]*[']*
    ;

UpperID
    : [A-Z][a-zA-Z0-9_]*[']*
    ;

ConstantInt
    : [0-9]+
    ;

ConstantString
    : '"' ( ESC | ~[\\"] )*? '"'
    ;

fragment ESC
    : '\\' ('"' | '\\')
    ;

WS
    : [ \t\n]+ -> skip
```

Commentary:

* The grammar is ambiguous with the ambiguity resolved through indentation.
