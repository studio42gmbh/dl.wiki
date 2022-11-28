# Synopsis

The annotation @dynamic can be applied to types and instances.
If you annotate a type with it the type shall allow instances to have dynamic attribute (see explanation here).
If you annotate an instance just this instance shall be allowed to have dynamic attribute (see explanation here).

# Example

```
type T @dynamic {}

// The instance t may now have the dynamic attributes max and other.
T t {
  max : 4;
  other : "Text";
}

```

# Contract

* Annotate type
* Annotate instance
* Annotate type makes all instances of type dynamic
* Annotate instance makes this instance dynamic