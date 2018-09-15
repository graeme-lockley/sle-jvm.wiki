Welcome to the sle-jvm wiki!

The compiler is broken into multiple passes:

* Parsing -> Typeless AST
* Typeless AST -> Typeless Core
* Typeless Core -> Typed Core
* Typed Core -> Java

These phases have the following definitions:

* Parsing: using an ANTLR generated parser produce an ANTLR specific representation of the parse tree.
* Typeless AST: an AST of the grammar as close as possible to the original parse tree.  No attempt is made to transform the AST into a form that is suited for the later translation needs.
* Typeless Core: a reduced AST with a smaller collection of constructs that make the further translation efforts easier.
* Typed Core: a reduced AST with embedded type information 
