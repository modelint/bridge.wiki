A Marking represents a set of mappings across a Bridge for a given purpose or feature.

For example, we may need to mark all sensor based attributes in a client domain so that they can be mapped to a value gathered and refined by a service domain. Multiple mappings are necessary to support this feature and they are all part of a marking we might call `sensor`.

Markings serve both an organizational and a functional purpose. Organizationally, it is helpful to organize the numerous mappings in a System so that we can manage and verify them. Functionally, we can bundle a Model Operation such as `read`, `update`, `create`, `delete` and so forth into a Marking such that it applies to all relevant Model Elements without having to define a separate mapping for each distinct Join Point. In the `sensor` marking example we want to map the `read` Model Operation for each mapped client attribute in the same Marking to the corresponding `read` Model Operation available in the service domain. Rather define a `Pressure – read`, `Temperature – read`, ... Join Point, we can just assume that a read on any attribute in the marking in one domain implies a corresponding read from a mapped attribute in the service domain.

Marking names must be unique system wide, so you can't reuse the same name in different Bridges of a System.

In the animation example, we want to mark a set of classes in the client domain and have their class names represented as identifier values in a single class in the animation service domain. This requires a mapping for each client class.



_This needs a lot of clarification, working on it_

### Identifiers
1. Name

### Attributes
#### Name

**Type:** Mark, based on String