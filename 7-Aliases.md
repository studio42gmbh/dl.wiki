# Overview

Alias allows to define another name for your types, annotations and pragmas.

```
ALIAS alias name;
```

Here is excerpt of the [parser definition](https://github.com/studio42gmbh/dl/blob/master/src/main/antlr4/de/s42/dl/parser/DLParser.g4) in [ANTLR4 grammar](https://github.com/antlr/antlr4/blob/master/doc/index.md):
```antlr
alias : 
	KEYWORD_ALIAS 
	aliasRedefinition 
	aliasDefinition 
	SEMI_COLON ;

aliasRedefinition : identifier ;
aliasDefinition : identifier ;
```


# Examples

```
alias boolean de.s42.dl.types.BooleanDLType;
alias Config Configuration;
```
