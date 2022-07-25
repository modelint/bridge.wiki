A Model Element is some instance of a Metaclass Entity.

For example, in the animation example described in [tn1](https://github.com/modelint/bridge/wiki/tn-1-Half-Table-Study:-Animation-Example),
 `Light`, `Camera`, and `Shape` are each Model Elements which themselves are all instances of the `Class` Metaclass 
Entity.

So imagine absolutely every element in a Model that can potentially be bridged to or from (minus the Metaclass 
Operations) and you have the population of a Model Element. For a Shlaer-Mellor Model this is going to be every 
instance of every class, every attribute, state, external entity operation and so on.

Rather than try to identify each such element using say state names or identifier attribute values, we assign a 
unique identifier, the BE ID, to everything. But we can save the naming information as descriptive data to make it 
easier to figure out what a BE ID value is representing using a Description attribute.

### Identifiers
1. ID + Model

### Attributes
#### Description

This is a name, qualified to some extent, that describes the Model Element. We can imagine using some kind of 
formatter to generate the name so that we can clearly see what metamodel instance is being repreented by any given 
BE ID value.

**Type:** Element Description, based on String