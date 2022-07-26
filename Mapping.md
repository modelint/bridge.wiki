The modeler can select some Bridgeable Element of a client Model, say a state, class, attribute, etc. and then 
define a counterpart element in a service Model. The two counterparts need not be defined by the same Metaclass.

If we consider the Elevator Case Study, for example, the `Lifecycle` of the `Cabin` class in the `Elevator
Application` Model might have a counterpart `Color` attribute of the `Icon` class in the `User Interface` Model. And
the `MOVING` state has a counterpart type selector (`MOVING`-`Color[Blue]`) along with a class to class
(`Cabin`-`Icon`) counterpart Mappint.

So a Mapping results when two Join Points, one service facing and one client facing, are bound together.

### Identifiers
1. SF BE + Service + Client + Marking

### Attributes

No non-referential attributes