_mint.bridge.tn.12 / Leon Starr / Version 0.2.0 / 22-7-17_

## Attribute to Instance

To have an Attribute in the client represented as an instance in the service, we need to map the Attribute and Identifier Attribute Metaclass Entities. Each animatable attribute in the client domain, is mapped to the `Parameter.Name` identifier attribute as shown:

[[images/tn-12-5.png]]

That's all the information we need to figure out what name value to use for each instance of Parameter.

Here are the populated tables:

[[images/tn-12-10.png]]

And the result of joining on the Bridgeable Element ID's give us:

[[images/tn-12-20.png]]

But we can't create an instance of Parameter without supplying a value for the `Actor type` referential attribute.

Here we are mapping a class name to an attribute name. This is similar to the Marking defined in tn11, but we are mapping from a class to an attribute which is not necessarily an identifier attribute. Here are the mapping tables for that:

[[images/tn-12-30.png]]

Next let's deal with the `Parameter.Value type` attribute. For each animatable attribute in the client domain we need to decide whether or not that type is represented by a numeric, interpolatable value in the Parameter domain. Color, for example, has the Color Temp data type. The base of this type is Rational which supports numeric interpolation. While we use a constrained type like Color Temp in the Scene Application domain because we need to be careful not to assign an illegal value, there is no such type defined in the Animation domain.

In this case we are mapping an attribute in the client domain, one of our animatable attributes, to a _value of an attribute_ in the service domain. Now there are only three values for `Value type`, `Rational`, `Integer`, and `String`. There is no interpolation on the last one which means that in a timeline, all intermediate values between two keyframes will be preceding keyframe value. Integers are interpolated, but rounded to the nearest integer, with full interpolation available for Rationals.

The modeler will be responsible for indicating which of the three choices apply to any given animatable property. There are clever ways to figure this out by examining the base type, but we'll leave that for a more advanced treatment. For now, let's put the relatively light burden on the modeler.

As it stands, our model of bridging doesn't support this mapping. That's because our only Bridgeable Entities are metamodel elements, Class, Attribute, etc. We don't have an `Attribute Value` metamodel element! That's because the population varies for many uses of the same model.

We could add a subclass to Bridge Element called Mapped Attribute Value. The naming is important since we won't populate that class with every possible attribute value. We only populate it with those values that are mapped across one or more Bridges. In our service domain, then we could add instances of Mapped Attribute Value for the `rational`, `integer`, and `string` values. The updated bridge class diagram looks like this:

[[images/bridge-subsystem/tn-1-140.png]]


Here are the tables the modeler must supply:

[[images/bridge-subsystem/tn-1-150.png]]

You may be starting to notice that the set of Bridge Element subclasses is expanding. Usually when you model a generalization with such a variety of subclasses it is a sign that you have a domain boundary. Is the bridge subsystem really its own domain? If so, we would mark Bridge Elements in the metamodel in a similar fashion to the animatable entities in our example. Use implicit bridging to populate the bridging domain itself?

Let's put a pin in that for now. But definitely worth revisiting.

We have one more Parameter attribute value to supply and that's the Parameter.Default value. Fortunately, there's a selector for that! We're going to use Mapped Attribute Value again on the client side. Remember that we don't really specify a value, we specify a selector that selects a value as specified in the Type domain. Only instead of mapping a selector that provides some specific value, we provide the Type's default value selector.

Here are the tables:

[[images/bridge-subsystem/tn-1-160.png]]

To set the value of Parameter.Default value for some the Parameter instance named `Color`, let's say, the associated type, Color Temp invokes its default selector. In Scrall this would be `Color Temp[default]` which would return, say `1000`.

We are now in a position to use marking and implicit bridging to provide all informatio necessary to populate the Actor Type and related Parameter instances.

This population must be performed prior to runtime.

At runtime, whenever we create an instance of Light, Camera, or Shape, a corresponding Actor must be created. To create an Actor we need to build a Timeline with an initial Event for each Parameter specified by that Actor's Actor Type. How do we accomplish all this with our implicit bridging mechanism?

## Run time mapping

Here we have a classic counterpart class situation. In fact, multiple classes in the client domain map to the same class in the service domain. At runtime, the mapping will actually be among instances. How do we map instances? We correlate their identifier values. Which identifiers? That actually could be left to the implementation in the case where some class has more than one identifier since all identifiers must be equally valid from a modeling perspective. In general, the number one identifier will most likely be chosen.

So it should be enough for the modeler to simply declare a class to class mapping using the following tables:

[[images/bridge-subsystem/tn-1-170.png]]

The implementation will be responsible for maintaining an unconditional correspondence among instance identifiers as required in a counterpart class mapping. This also means automatically creating and deleting instances. So the implementation will be responsible for binding the create and delete actions across the bridge.

We'll need to define an External Entity in the service domain that supplies the implicitly invoked create and delete actions. It will look like this:

[[images/bridge-subsystem/tn-1-180.png]]





