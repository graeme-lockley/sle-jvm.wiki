The following describes the grammar of the language that is under development.  Note that the grammar is expressed in an LL(1) parsable form.

```text
module
    : export? imports declaration* EOF
    ;


export
    : 'export' exportedName ( ',' exportedName ) *
    ;

exportedName
    : LowerID
    | UpperID
    | UpperID '(' '...' ')'
    | operatorID
    ;


imports
    : import ( import ) *
    |
    ;

import
    : 'import' ImportURN ( 'as' UpperID | ) ( 'exposing' importName ( ',' importName ) | )
    ;

importName
    : LowerID
    | UpperID
    | UpperID '(' ( '...' | UpperID ( ',' UpperID )* ')'
    | operatorID
    ;


operatorID
    : '(' Op ')'
    ;

 
declaration
    : 'typealias' UpperID '=' type
    | 'type' UpperID LowerID* '=' typeConstructor ( '|' typeConstructor )*
    | letDeclaration
    ;


letDeclaration
    : valueDeclarationID ':' type
    | valueDeclarationID argumentPattern* '=' expression
    | valueDeclarationID argumentPattern* ( '|' expression '=' expression )+
    ;


valueDeclarationID
    : LowerID
    | operatorDeclarationID
    ;

operatorDeclarationID
    : '(' Op ConstantInt ( 'left' | 'right' | 'none' )  ')'
    ;


typeConstructor
    : UpperID ( termType | QualifiedUpperID )*
    ;


expression
    : letExpression
    ;

letExpression
    : 'let' ( letDeclaration )* in letExpression
    | caseExpression
    ;

caseExpression
    : 'case' expression 'of' caseItem+
    | binaryOpExpression
    ;

caseItem
    : pattern '->' expression
    ;

binaryOpExpression
    : lambdaExpression ( Op lambdaExpression )*
    ;

lambdaExpression
    : '\\' argumentPattern+ '->' expression
    | ifExpression
    ;

ifExpression
    : 'if' expression 'then' expression 'else' expression
    | callExpression
    ;

callExpression
    : fieldProjectionExpression+
    ;

fieldProjectionExpression
    : term ( '.' LowerID )*
    ;

term
    : '(' ( expression ( ',' expression )* )? ')'
    | '(' Op ')'
    | ConstantInt
    | 'True'
    | 'False'
    | ConstantString
    | '!' expression
    | QualifiedLowerID
    | QualifiedUpperID
    | '[' ( expression ( ',' expression )* )? ']'
    | '{' ( LowerID '|' )? ( LowerID '=' expression ( ',' LowerID '=' expression )* )? '}'
    ;


pattern
    : constructorPattern
    ;

constructorPattern
    : QualifiedUpperID argumentPattern*
    | consOperatorPattern
    ;
     
argumentPattern
    : QualifiedUpperID
    | consOperatorPattern
    ;

consOperatorPattern
    : termPattern ( '::' termPattern )*
    ;

termPattern
    : ConstantInt
    | 'True'
    | 'False'
    | ConstantString
    | '[' ( pattern ( ',' pattern )* )? ']'
    | LowerID
    | '(' ( pattern ( ',' pattern )* )? ')'
    | '_'
    | '{' ( name ( '=' pattern )? ( ',' name ( '=' pattern )? )* )? '}'
    ;


type
    : adtType ( '->' type )+
    ;

adtType
    : QualifiedUpperID adtType*
    | termType
    ;

termType
    : LowerID
    | '(' ( type ( ',' type )* )? ')'
    | '{' ( LowerID ':' type ( ',' LowerID ':' type )* )? '}'
    ;


QualifiedLowerID
    : LowerID
    | UpperID '.' LowerID
    ;


QualifiedUpperID
    : UpperID
    | UpperID '.' UpperID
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

ImportURN
    : ImportURNPrefix ":" ( ImportURNESC | ~[\\ \t\n] )*?
    ;

fragment ImportURNPrefix
    : "file"
    | "github"
    ;

fragment ImportURNESC
    : '\\' (' ' | '\\' | '\n' | '\t\ )
    ;


WS
    : [ \t\n]+ -> skip
    ;
```

Commentary:

* The grammar is ambiguous with the ambiguity resolved through indentation.