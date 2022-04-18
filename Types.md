# Overview

Types allow to define the allowed entities in your domain dialect. They provide a flexible hierarchical system.
Type names have to be unique. Simple types represent a data type like String, UUID, .... Complex types represent class/struct-like data.
Types can easily be extended (See https://github.com/studio42gmbh/dl/tree/master/src/main/java/de/s42/dl/types)

```
EXTERN TYPE name;

( FINAL | ABSTRACT )? TYPE name @annotation* 
( EXTENDS parent (, parent )* )? 
( CONTAINS contained (, contained )* )?
{
  type ( < type (, type)* > )? name @annotation* ( : ("default" | instance | $reference ))? ;

  REQUIRE moduleId;
}
```


# Examples

```
extern type de.s42.dl.types.ObjectDLType; 

final type Achievement @dynamic extends Object
{
	Symbol hrid @required @length(3, 100) @unique;
	UUID id @generateUUID @required;
}

type User @dynamic @contain(Media, 0, 100) extends Object contains Media
{
	String login @required @length(3, 100) @unique;
	UUID id @generateUUID @required;
	boolean active : true;
	MemberStatus status : Guest;
	Array<Achievement> achievements;
}
```