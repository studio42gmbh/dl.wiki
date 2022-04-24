# Overview

Require other modules to be loaded. The resolvers can be extended. 
By default they provide a file and a resource resolvment in the java implementation.
Resolvers can easily be extended for BaseDLCore (See https://github.com/studio42gmbh/dl/tree/master/src/main/java/de/s42/dl/core/resolvers)

```
REQUIRE moduleId;

REQUIRE "path/moduleId";
```

Here is excerpt of the [parser definition](https://github.com/studio42gmbh/dl/blob/master/src/main/antlr4/de/s42/dl/parser/DLParser.g4) in [ANTLR4 grammar](https://github.com/antlr/antlr4/blob/master/doc/index.md):
```antlr
require : 
	KEYWORD_REQUIRE 
	requireModule 
	SEMI_COLON ;

requireModule : symbolOrString ;
```



# Examples

```
require "de/s42/dl/examples/dlonly/types.dl";
```             
