The following describes the grammar of the language that is under development for the next feature.

```text
module
    : declaration*
    ;


declaration
    : 'typealias' UpperID '=' type
        # TypeAliasDeclaration
    | 'type' UpperID LowerID* '=' typeConstructor ( '|' typeConstructor )*
        # TypeDeclaration
    | LowerID ':' type
        # LetSignature
    | LowerID+ '=' expression
        # LetDeclaration
    | LowerID+ ( '|' expression '=' expression)+
        # LetGuardDeclaration
    ;


typeConstructor
    : UpperID ( {notStartOfLine()}? type) *
    ;


expression
    : 'case' expression 'of' caseItem+
        # CaseExpression
    | expression op=('*' | '/') expression
        # MultiplicativeExpression
    | expression op=('+' | '-') expression
        # AdditiveExpression
    | expression op=('==' | '!=' | '<=' | '<' | '>=' | '>') expression
        # RelationalOpExpression
    | expression op='&&' expression
        # BooleanAndExpression
    | expression op='||' expression
        # BooleanOrExpression
    | '\\' LowerID+ '->' expression
        # LambdaExpression
    | 'if' expression 'then' expression 'else' expression
        # IfExpression
    | term ( {notStartOfLine()}? term )*
        # CallExpression
    ;


caseItem
    : pattern '->' expression
    ;

term
    : '(' expression ')'
        # ParenExpression
    | ConstantInt
        # ConstantIntExpression
    | 'True'
        # TrueExpression
    | 'False'
        # FalseExpression
    | ConstantString
        # ConstantStringExpression
    | '!' expression
        # NotExpression
    | LowerID
        # LowerIDExpression
    | UpperID
        # UpperIDExpression
    | '(' ')'
        # UnitValueExpression
    ;

pattern
    : ConstantInt
        # ConstantIntPattern
    | 'True'
        # TruePattern
    | 'False'
        # FalsePattern
    | ConstantString
        # ConstantStringPattern
    | '(' ')'
        # UnitPattern
    | LowerID
        # LowerIDPattern
    | UpperID pattern*
        # UpperIDPattern
    | '(' pattern ')'
        # ParentPattern
    ;

type
    : LowerID
        # LowerIDType
    | UpperID
        # UpperIDType
    | '(' typeArgument ')'
        # TypeArgumentType
    | <assoc=right> type '->' type
        # ArrowType
    | '(' ')'
        # UnitType
    ;

typeArgument
    : UpperID ( {notStartOfLine()}? type )*
        # ParameterTypeArgument
    | type
        # RecursiveTypeArgument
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


### Precedence

The following table lists the operators and their associated precedence.  Although these operators have not been 
included into the grammar this serves as a working list.

| Operators | Description |
|-----------|-------------|
| if        | if-then-else |
| let       | Local declarations |
| where     | Local declarations within the let expression |
| case      | Case expression |
| <\| \|> | Backwards and forwards pipe |
| o | Function composition |
| -> | Lambda functions |
| & | Composition |
| \|\| | Boolean or |
| && | Boolean and |
| == != < <= > >= | Relational operators |
| + - | Additive operators |
| * / | Multiplicative operators |
| f x | Function application |
| obj.n | Reference an object's field |
| ! | Constants and reference |