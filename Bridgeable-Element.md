An element that can be mapped across to Bridge to some counterpart is a Bridgeable Element. This is typically some instance of a Metaclass Entity. For example, consider the `class` Metaclass Entity from the Shlaer-Mellor Metamodel. In the animation example, we map from the `Light`, `Camera`, and `Shape` classes to an `Actor` class. Each of these is an instance of the `class` Metaclass Entity.

A Metaclass Operation may also be mapped, but in this case the Metaclass Operation instance is generic. For example, the `create action` does not specify what specific `class` is instantiated. In our example it applies equally to `Light`, `Camera`, `Shape`, and `Actor`. Similarly, if we map the `update action`, we do with without regard to which specific `attribute` is being updated.

Prior to defining any Marking or Mapping, a population of Bridgeable Elements is created by scanning a populated Metamodel. Only a small subset of these Bridgeable Elements will actually participate in any Bridge. So it is important to understand the the population of Bridgeable Elements are only potential Bridge participants. Only when a Bridgeable Element is established as a Join Point does it actually participate in a Mapping.

### Identifiers
1. ID + Model

### Attributes
#### ID
An ID unique to a Model such as `BE1`, `BE2`, ...

**Type:** BE ID, based on Nominal