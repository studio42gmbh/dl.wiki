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


#### Examples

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
