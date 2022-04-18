# Overview

Require other modules to be loaded. The resolvers can be extended. 
By default they provide a file and a resource resolvment in the java implementation.
Resolvers can easily be extended for BaseDLCore (See https://github.com/studio42gmbh/dl/tree/master/src/main/java/de/s42/dl/core/resolvers)

```
REQUIRE moduleId;

REQUIRE "path/moduleId";
```


# Examples

```
require "de/s42/dl/examples/dlonly/types.dl";
```             
