_mint.bridge.tn.11 / Leon Starr / Version 0.2.0 / 22-7-17

In this tech note we will be using the Animation example and will be using terminology from the [Shlaer-Mellor Metamodel](https://github.com/modelint/shlaer-mellor-metamodel).

Our first mapping is from those classes in the application domain that are to be animated. We want to create an instance for each in the `Actor Type` class.

Specifically, we want each class name of a marked class (Animatable Entity marking) in the Scene Application domain (client) to be a value of `Actor Type.Name` attribute for some instance of the Actor Type class.

Now there is no metamodel element for a class name, but we do have [Class](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Class), and that provides `Class.Name`, so that's the [[Metaclass Entity]] of interest on the client side.

On the service side we are interested in `Actor Type.Name` which happens to be an identifier. This is no coincidence, it has to be an identifier, otherwise we don't guarantee a separate instance per class in the client. The most specific Bridge Element would actually be [Identifier Attribute](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Identifier-Attribute). Since we don't want to map the Class.Name to multiple Identifier Attributes, we won't use Identifier. It's one specific Identifier Attribute that we need to target, and it really needs to also be the whole Identifier, i.e. a single attribute identifier.

Our tables then would look like this:


[[images/bridge-subsystem/tn-11-10.png]]

The marking process prior to system assembly will populate the Join Point and, most importantly, the Service Facing Join Point class. This provides all information to generate these combined half tables, by performing joins on the Bridge Element subclasses using the BE ID's.

[[images/bridge-subsystem/tn-11-20.png]]

This is all the information the model compiler needs from the modeler to build the class to instance mapping. Specifically, the analyst names a marking, chooses the two Bridge Element subclass to map and instantiates the Join Point super and subclasses. In practice, the marking facility should be able to perform the population of the Join Point classes automatically.

How is this information used? We need to think about whether something happens at runtime or during system assembly. In the latter case, we need to generate an initial population in the service domain before that domain is compiled. And this is what we want to do with our example.

Some feature triggered at assembly time must take the Service Facing Join Point population (or the joined half tables) as input and then create an initial instance population for the Actor Type class.

But we also need to generate an initial population of the Parameter instances, each referencing an instance of Actor Type, so let's see what's required to get that accomplished. In fact, let's consider all the mappings we will need to create an instance of Parameter.

[[images/bridge-subsystem/tn-1-100.png]]

Hmm, there's a lot of work to do, so let's simplify a bit and focus on a simplified Parameter instance with nothing more than the Name and `Actor type` attribute values set. Then we'll see what we can do about the rest.