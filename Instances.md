# Overview

Instances are your data. Each instance has a type and can then define its attribute values. Also assignments of references are allowed.
Names of named instances have to be unique in the same container.
Instances can easily be extended (See https://github.com/studio42gmbh/dl/tree/master/src/main/java/de/s42/dl/instances)

```
type name? @annotation* {

  type? name : ( value | instance | $reference ) ;

  instance

  REQUIRE moduleId;
}
```


# Examples

```
Achievement dailySmasher {
	hrid : DailySmasher;
	id : "16e6b093-59bc-4f6c-9560-bd5789adda0f";
}

Config config @export {
	debug : true;

	User arthur {
		login : "Arthur";
	}

	User thomas {
		login : "Thomas";
		status : VIP;
		achievements : $hundredLogins;
	}

	User ben {
		login : "Ben";
		status : Member;
		customValue : "Only set for Ben";
		achievements : $dailySmasher, $hundredLogins;

		Media {
			display : "Module File";
			path : "de/s42/dl/examples/dlonly/module.dl";
			tags : dl, favorites, ascii;
		}
	}
}
```
