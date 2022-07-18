A Marking represents a set of mappings across a Bridge with the intent of defining a complete entity for a given purpose.

In the animation example we define a Marking so that all classes in the client with animatable properties are represented as an instance of the Actor class in the service. This requires a number of join points and mappings all associated with the same Marking which we might call `animatable entity`. We can also choose the name from a single target entity which, in this case is the Actor class, so we could name the Marking `actor`.

Marking names must be unique system wide, so you can't reuse the same name in different Bridges of a System.

In the animation example, we want to mark a set of classes in the client domain and have their class names represented as identifier values in a single class in the animation service domain. This requires a mapping for each client class.



_This needs a lot of clarification, working on it_

### Identifiers
1. Name

### Attributes
#### Name

**Type:** Mark, based on String