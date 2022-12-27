# Overview

The assert keyword allows to assert if a certain expression is true before continuing the parsing.


```
assert test ( : message )? ;
```

Here is excerpt of the [parser definition](https://github.com/studio42gmbh/dl/blob/master/src/main/antlr4/de/s42/dl/parser/DLParser.g4) in [ANTLR4 grammar](https://github.com/antlr/antlr4/blob/master/doc/index.md):

```antlr
assert : 
  KEYWORD_ASSERT assertTest ( COLON assertMessage )? SEMI_COLON ;

assertTest : expression ;
assertMessage : expression ;
```


# Examples

```
assert (1 + 3) == 3;
assert $OS == Windows : "OS has to be Windows but is " + $OS;
```