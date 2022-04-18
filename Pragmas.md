# Overview
Pragmas allow you to set system properties like i.e. if you are allowed to define further types etc.
Pragmas can easily be extended (See https://github.com/studio42gmbh/dl/tree/master/src/main/java/de/s42/dl/pragmas)

```
PRAGMA name ( (parameter (, parameter )* ) )?;
```


# Examples

```
pragma definePragma(de.s42.dl.pragmas.DisableDefineAnnotationsPragma);
pragma disableDefineTypes;
pragma disableDefineAnnotations;
pragma disableDefinePragmas;
pragma disableRequire;
```
                