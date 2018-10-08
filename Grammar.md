The following describes the grammar of the language that is under development for the next feature.

```text
Module = 
    {Declaration};
      
Declaration =
    lowerID '=' Expression;

Expression =
    IfExpression;
    
IfExpression =
    IF LambdaExpression THEN LambdaExpression ELSE LambdaExpression
  | LambdaExpression;
  
LambdaExpression =
    lowerID {lowerID} '->' Expression
  | BooleanOrExpression;
  
BooleanOrExpression =
    BooleanAndExpression {'||' BooleanAndExpression}; 
    
BooleanAndExpression =
    RelationalOpExpression {'&&' RelationalOpExpression}; 
    
RelationalOpExpression =
    AdditiveExpression {['==' | '!=' | '<' | '<=' | '>' | '>='] AdditiveExpression}; 

AdditiveExpression =
    MultiplicativeExpression {['+' | '-'] MultiplicativeExpression};

MultiplicativeExpression =
    FunctionalApplicationExpression {['*' | '/'] FunctionalApplicationExpression};
    
FunctionalApplicationExpression =
    TerminalExpression {TerminalExpression};
    
TerminalExpression =
    '(' Expression ')'
  | CONSTANTINT
  | CONSTANTBOOL
  | CONSTANTSTRING
  | '!' Expression
  | lowerID;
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