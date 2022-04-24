# Overview

Pragmas allow you to set system properties like i.e. if you are allowed to define further types etc. 
Pragmas can easily be extended.
Technically a Pragma is getting executed during parse time at the point in the DL file. You can parameterize pragmas.
The default parser just executes pragmas if it is allowed to execute pragmas in the core.

```
PRAGMA name ( (parameter (, parameter )* ) )?;
```

Here is excerpt of the [parser definition](https://github.com/studio42gmbh/dl/blob/master/src/main/antlr4/de/s42/dl/parser/DLParser.g4) in [ANTLR4 grammar](https://github.com/antlr/antlr4/blob/master/doc/index.md):
```antlr
pragma : 
	KEYWORD_PRAGMA 
	pragmaName
	staticParameters? 
	SEMI_COLON ;

pragmaName : identifier ;
```


# Examples

```
pragma definePragma(de.s42.dl.pragmas.DisableDefineAnnotationsPragma);

pragma disableDefineTypes;
```


# Extend Pragmas

You wan write your own pragmas and map them into the core.
See [Package Source](https://github.com/studio42gmbh/dl/tree/master/src/main/java/de/s42/dl/pragmas)


Either derive directly from DLPragma or use the AbstractDLPragma abstract base class for convenience.


## Interface DLPragma

[Source Code](https://github.com/studio42gmbh/dl/blob/master/src/main/java/de/s42/dl/DLPragma.java)

```
public interface DLPragma extends DLEntity
{
  public void doPragma(DLCore core, Object... parameters) throws InvalidPragma;
}
```


## Abstract Base Class DLPragma

Provides helper methods for implementing pragmas.

[Source Code](https://github.com/studio42gmbh/dl/blob/master/src/main/java/de/s42/dl/pragmas/AbstractDLPragma.java)


## Example Implementation

```
public class MyPragma extends AbstractDLPragma
{
  public MyPragma()
  {
    super("myPragma");
  }

  @Override
  public void doPragma(DLCore core, Object... parameters) throws InvalidPragma
  {
    parameters = validateParameters(parameters, new Class[]{Path.class});

    // do stuff
  }
}
```


# Default Implementations

The following implementations are part of the core library.


## basePath

Allows to set the current base path of the core relative to the working directory.

[Source Code](https://github.com/studio42gmbh/dl/blob/master/src/main/java/de/s42/dl/pragmas/BasePathPragma.java)

```
pragma basePath(relativePath);
```


### Example

```
pragma basePath("../data");
```


## definePragma

Allows to map another pragma into the core.

[Source Code](https://github.com/studio42gmbh/dl/blob/master/src/main/java/de/s42/dl/pragmas/DefinePragmaPragma.java)

```
pragma definePragma(pragmaImplementationClass);
```


### Example

```
pragma definePragma(my.app.MyPragma);
```


## disableDefineAnnotations

Disables possibility to define new annotations in the core.

[Source Code](https://github.com/studio42gmbh/dl/blob/master/src/main/java/de/s42/dl/pragmas/DisableDefineAnnotationsPragma.java)

```
pragma disableDefineAnnotations;
```


## disableDefinePragmas

Disables possibility to define new pragmas in the core.

[Source Code](https://github.com/studio42gmbh/dl/blob/master/src/main/java/de/s42/dl/pragmas/DisableDefinePragmasPragma.java)

```
pragma disableDefinePragmas;
```


## disableDefineTypes

Disables possibility to define new types in the core.

[Source Code](https://github.com/studio42gmbh/dl/blob/master/src/main/java/de/s42/dl/pragmas/DisableDefineTypesPragma.java)

```
pragma disableDefineTypes;
```


## disableRequire

Disables possibility to require other modules in the core.

[Source Code](https://github.com/studio42gmbh/dl/blob/master/src/main/java/de/s42/dl/pragmas/DisableRequirePragma.java)

```
pragma disableRequire;
```
             