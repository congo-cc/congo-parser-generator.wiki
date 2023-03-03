It is our considered view that a tool having a plethora of configuration options can make it far less usable. Or, at the very least, if there are a lot of configuration options, the neophyte user should be able to ignore them for the most part. One key aspect of this is having sensible defaults that correspond to the typical usage scenarios. Another aspect is simply having naming conventions so that the tool can infer the names of files and their locations, etcetera.

## Naming and Source Code Organization Conventions in CongoCC

Consider a project to develop a parser for a fictitious programming language called `Foo`. Assume further that the grammar file is called `Foo.ccc` Here are the out-of-the-box conventions if you do not override them with any configuration options:

- The name of the generated parser class will be `FooParser` and the name of the generated lexer class will be `FooLexer`. The naming is automatic, simply based on the name of the input file, `Foo.ccc`. In this spot, we simply assume that the *base name* we are going to use is *Foo*, which we get from chopping off the `.ccc` extension. (Note that there is nothing special about that extension. It would cut off any extension, so if it was `Foo.my-grammar`, for example, it would amount to the same thing.) 
- If you want to override this, you can use the `BASE_NAME` setting. So, if you have `BASE_NAME=Bar;` at the top of your grammar file, it will generate your parser and lexer as `BarParser` and `BarLexer` respectively. You could even set `BASE_NAME` to the empty string, your parser and lexer would just be `Parser` and `Lexer`. (*If you like that, why not?*)
- If you don't like this XXXParser/XXXLexer convention, you can use the separate settings `PARSER_CLASS` and `LEXER_CLASS` to name them something else entirely. *Chacun à son gout!*

In CongoCC, all classes are generated in a package. (N.B. Unlike its predecessor, JavaCC 21, CongoCC will not generate code into the default/unnamed package.) In typical usage, CongoCC generates the code in two packages, the *parser package* and the *node package*. (N.B. If you do not have tree-building enabled, then there is no node package.) The way you specify these packages is with the settings `PARSER_PACKAGE` and `NODE_PACKAGE` respectively. If you do not specify these, the parser package is taken to be the name of the parser class, in lower case. So, in the above example, in which your parser/lexer names are set by convention -- i.e. the grammar is `Foo.ccc` and the parser and lexer are `FooParser` and `FooLexer` respectively, with nothing else specified, the parser package and node package are `fooparser` and `fooparser.ast` respectively. 

The location of the generated files, again, *by default*, is relative to the location of the grammar file. Thus, if your `Foo.ccc` is located in `~/myprojects/foo/grammar/Foo.ccc`, then the parser (and related classes) will be generated in `~/myprojects/foo/grammar/fooparser` and all the various node subclasses will be generated in `~/myprojects/foo/grammar/fooparser/ast`. 

You will likely want to override this and the way to do it is with the `BASE_SRC_DIR` setting. This can be either a relative directory (relative to the grammar file) or an absolute directory. You will almost always want to use a relative directory because that tends to be more robust. It means that you can move your entire directory structure to some other location and everything should continue to work. Thus, you might specify:

         BASE_SRC_DIR="../src/java";

In that case, the parser and node directories would be `~/myprojects/foo/src/java/fooparser` and `~/myprojects/foo/src/java/fooparser/ast`. And, of course, if you specified your own `PARSER_PACKAGE` and `NODE_PACKAGE` settings, the output directories directories reflect that, but they would be relative to the `../src/java` base directory location. Suppose you specified:

        PARSER_PACKAGE="org.foolang.parser";

In that case, your parser code would be generated in `~/myprojects/foo/src/java/org/foolang/parser` and the code for the generated nodes would be in `~/myprojects/foo/src/java/org/foolang/parser/ast`. (Note that if you do not specify a node package, but only a parser package, it simply tacks `.ast` to the end of that to get the node package.)        

Note that the `BASE_SRC_DIR` setting can be specified on the command line using the `-d` option. The setting on the command-line has priority over what is specified in the grammar file.