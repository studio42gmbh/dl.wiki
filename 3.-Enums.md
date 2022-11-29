# Overview

Enums allow to define enumerations. In the java implementation native enumerations can easily be loaded as types with DLCore.createEnum(...)
Enums like types can easily be extended (See https://github.com/studio42gmbh/dl/blob/master/src/main/java/de/s42/dl/types/DefaultDLEnum.java)

```
EXTERN ENUM name;

ENUM name @annotation*
{
  value (, value)* (,)?
}
```

Here is excerpt of the [parser definition](https://github.com/studio42gmbh/dl/blob/master/src/main/antlr4/de/s42/dl/parser/DLParser.g4) in [ANTLR4 grammar](https://github.com/antlr/antlr4/blob/master/doc/index.md):
```antlr
enumDefinition : 
	KEYWORD_EXTERN? 
	KEYWORD_ENUM 
	enumName
	annotation* 
	( enumBody | SEMI_COLON ) ;

enumName : identifier;
enumBody : SCOPE_OPEN enumValueDefinition ( COMMA enumValueDefinition )* COMMA? SCOPE_CLOSE ;
enumValueDefinition : symbolOrString ;
```


# Examples

```
extern enum de.myapp.Status;

enum MemberStatus 
{
	Guest, 
	Member, 
	Gold, 
	VIP,
}
```             
