# Overview

Annotations allow you to give qualities, contracts, ... to your types, attributes and instances.
Annotations are to be applied to the annotated element at the moment of definition.
Annotations can easily be extended (See https://github.com/studio42gmbh/dl/tree/master/src/main/java/de/s42/dl/annotations)

```
EXTERN ANNOTATION name;
```

when using annotations in types, pragmas, enums and instances you use them with a @ before like:
```
...  @annotation( parameter (, parameter )* ) ...
```


Here is excerpt of the [parser definition](https://github.com/studio42gmbh/dl/blob/master/src/main/antlr4/de/s42/dl/parser/DLParser.g4) in [ANTLR4 grammar](https://github.com/antlr/antlr4/blob/master/doc/index.md):
```antlr
annotationDefinition : 
	KEYWORD_EXTERN 
	KEYWORD_ANNOTATION 
	annotationDefinitionName
	SEMI_COLON ;

annotationDefinitionName : identifier;

annotation : 
	AT 
	annotationName
	staticParameters? ;

annotationName : identifier ;
```

# Examples

```
extern annotation de.s42.dl.annotations.DynamicDLAnnotation;
```
