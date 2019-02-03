Welcome to the sle-jvm wiki!

The compiler is broken into multiple passes:

* Parsing -> Typeless AST
* Typeless AST -> Typeless Pattern
* Typeless Pattern -> Typed Pattern
* Type Pattern -> Typed Core
* Typed Core -> Java

These phases have the following definitions:

* Parsing: original used ANTLR but struggled to get the layout based syntax working sufficiently well so hand crafted the parser.
* Typeless AST: an AST of the grammar as close as possible to the original parse tree.  No attempt is made to transform the AST into a form that is suited for the later translation needs.
* Typeless Pattern: a reduced AST in a form that will supporting typing.
* Typed Pattern: a reduced AST with a smaller collection of constructs that make the further translation efforts easier.
* Typed Core: a further reduced AST with the pattern matching translated into a lambda centered language containing embedded type information 