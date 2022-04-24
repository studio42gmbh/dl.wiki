In attribute assignments you can use expressions like 3 + 4 etc. You can concatenate strings, do boolean and numeric terms.

Here is excerpt of the [parser definition](https://github.com/studio42gmbh/dl/blob/master/src/main/antlr4/de/s42/dl/parser/DLParser.g4) in [ANTLR4 grammar](https://github.com/antlr/antlr4/blob/master/doc/index.md):
```antlr
expression : 
	PARENTHESES_OPEN expression PARENTHESES_CLOSE
	| expression POW expression
	| expression ( MUL | DIV ) expression
	| expression ( PLUS | MINUS ) expression
	| expression ( AND | OR | XOR | EQUALS ) expression
	| NOT expression
	| MINUS? atom ;

atom : FLOAT_LITERAL | INTEGER_LITERAL | BOOLEAN_LITERAL | STRING_LITERAL | SYMBOL | REF ;
```

This allows you to create complex nested expressions consisting of doubles, ints and references like:
```js
Double v : 1.33; Double t : (6.5 * (7.12 + -$v) - 5.3E2 * (5 - 3)) / 3.0;
```

For further details on the possibilites read the unit tests [test package](https://github.com/studio42gmbh/dl/tree/master/src/test/java/de/s42/dl/expressions)
* [boolean expressions](https://github.com/studio42gmbh/dl/blob/master/src/test/java/de/s42/dl/expressions/BooleanExpressionsTest.java)
* [numeric expressions](https://github.com/studio42gmbh/dl/blob/master/src/test/java/de/s42/dl/expressions/NumericExpressionsTest.java)
* [string expressions](https://github.com/studio42gmbh/dl/blob/master/src/test/java/de/s42/dl/expressions/StringExpressionsTest.java)
* [reference expressions](https://github.com/studio42gmbh/dl/blob/master/src/test/java/de/s42/dl/expressions/ReferenceExpressionsTest.java)
