The following describes the grammar of the language that is under development.  Note that the grammar is expressed in an LL(1) parsable form.

```text
module
    : export? imports declaration* EOF
    ;


export
    : 'export' exportedName ( ',' exportedName ) *
    ;

exportedName
    : QualifiedLowerID
    | QualifiedUpperID
    | QualifiedUpperID '(' '...' ')'
    ;


QualifiedLowerID
    : LowerID
    | UpperID '.' LowerID
    ;


QualifiedUpperID
    : UpperID
    | UpperID '.' UpperID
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
    ;

 
declaration
    : 'typealias' UpperID '=' type
    | 'type' UpperID LowerID* '=' typeConstructor ( '|' typeConstructor )*
    | LowerID ':' type
    | LowerID argumentPattern* '=' expression
    | LowerID argumentPattern* ( '|' expression '=' expression)+
    ;


typeConstructor
    : UpperID type*
    ;


expression
    : caseExpression
    ;

caseExpression
    : 'case' expression 'of' caseItem+
    | multiplicativeExpression
    ;

caseItem
    : pattern '->' expression
    ;

multiplicativeExpression
    : additiveExpression ('*' | '/') additiveExpression
    | additiveExpression
    ;

additiveExpression
    : relationOpExpression ('+' | '-') relationOpExpression
    | relationOpExpression
    ;

relationOpExpression
    : booleanAndExpression ('==' | '!=' | '<=' | '<' | '>=' | '>') booleanAndExpression
    | booleanAndExpression
    ;

booleanAndExpression
    : booleanOrExpression '&&' booleanOrExpression
    | booleanOrExpression
    ;

booleanOrExpression
    : lambdaExpression '||' lambdaExpression
    | lambdaExpression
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
    : term+
    ;

term
    : '(' expression ')'
    | ConstantInt
    | 'True'
    | 'False'
    | ConstantString
    | '!' expression
    | QualifiedLowerID
    | QualifiedUpperID
    | '()'
    ;


pattern
    : constructorPattern
    ;

constructorPattern
    : QualifiedUpperID argumentPattern*
    | termPattern
    ;
     
argumentPattern
    : QualifiedUpperID
    | termPattern
    ;

termPattern
    : ConstantInt
    | 'True'
    | 'False'
    | ConstantString
    | '()'
    | LowerID
    | '(' pattern ')'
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
    | '(' type ')'
    | '(' ')'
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