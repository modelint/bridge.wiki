_mint.bridge.tn.1 / Leon Starr / Version 0.3.2 / 22-7-22_

This note explores the concepts first defined in Sally Shlaer's [\[BB94\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#bb94-building-bridges-a-preliminary-report) to some real world as well as contrived modeling examples.

The goal is to discover the _minimum_ amount of information that the analyst/modeler must supply to define the required mappings from model elements of a client domain to corresponding model elements of a service domain. Implicit (declarative) mappings are preferred over explicit (procedural) mappings.

Consider an instance of elevator cabin in the elevator management domain (client) entering the state `MOVING` and a corresponding icon instance in the user interface domain (service) simultaneously changing its color to orange. We prefer not to require that the model provide actions to explicitly look up the icon identifier and trigger the color change. Instead, the cabin simply enters its state and goes about its business with no explicit announcement.

The modeler does, however, need to specify that the cabin and icon are classes are counterparts and that certain states are mapped to certain color values. The MX (model execution) architecture is then free to supply whatever mechanisms are necessary to enable these mappings in an implementation. We don't want the modeler specifying implementation, but we also don't want the modeler to leave out key information about the application.

The purpose of this and subsequent studies exploring different examples is to figure out how to thread that needle systematically. We don't want the modeler to rig up an ad hoc specification for each desired mapping. Instead, we want to get ahead of the problem and define a wide variety, if not complete, set of implicit bridge options so that the modeler simply chooses from a set of options and fills in some systematically composed tables. Future tooling could then automate the process to make it even easier by supplying a visual marking and mapping facility.

---

We'll address the elevator application and other examples in subsequent tech notes.

In this note we begin with an animation system example. In this example, the application domain defines a virtual theatre stage where various objects with animatable properties can be positioned. A light source class, for example, might have attributes such as color temperature and intensity. A shape class could have its size and texture changed. A camera class might have a focus and zoom setting. Numerous other attributes exist, but this should be enough for our exercise.

The Scene Application domain defines the kinds of things that can be placed on the stage, their properties, and their various structural relationships, filters affixed to a camera, for example. The Scene Application will take on the role of a client domain with respect to an Animation domain playing the service role.

The Animation domain views the world as a big set of parameters, a timeline and a series of events in time where values are specified (not to be confused with model events). This domain doesn't know anything about the purpose or structural relationships between a light, camera, and a shape. This domain just sees independent property values varying over time. For all it cares, those properties could represent parameters in medical instrumentation. Here we see the two domains and a client service relationship.

[[images/bridge-subsystem/tn-1-10.png]]

Now let's take a look at an excerpt of the Animation domain's class diagram:

[[images/bridge-subsystem/tn-1-20.png]]

And here are a few classes in the Scene Application having one or more attributes each that can be animated:

[[images/bridge-subsystem/tn-1-30.png]]

Now let's see how a given use case would work across both of these domains.

A user creates a new animation. It's going to be very simple. It will consist of a single instance of Light (in the application domain), a single instance of Camera and two instances of Shape. The identifiers of each are `H2-S3` for the Light instance, `CAM1-STG3` for the Camera instance and `S1` and `S2` for the two Shape instances.

We create these instances primarily in the Scene Application. You can imagine a user interface that let's us create instances putting them in various locations on a stage. Now we haven't shown x,y,z locations, stages, and so forth in our application excerpt since all we care about are a very small subset of animatable attributes and we're ignoring the structural rules that would be enforced in the Scene Application, like how many filters you can put on a Camera, etc.

Now, I said 'primarily' since the Animation domain does get involved a bit. Let's take a look at things from the perspective of that service domain.

A movie consists of some number of Actors each having one or more Parameters. The values of these Parameters change over the course of the movie. Consider just one Actor and one Parameter in a movie. Let's say the Actor corresponds to some instance of Light in the Scene Application. That Actor would be associated with two Parameters, Intensity and Color. Each of these Parameters corresponds to an attribute value of some instance of the Light class in the application.

When a new instance of Actor is created, it creates an Event for each of its Parameters at time zero in the Movie. A default value is set for each based on its Parameter Type. Doing nothing else, the Actor will hold these same values for the duration of the movie. Let's assume our movie runs for 10 seconds.

[[images/bridge-subsystem/tn-1-40.png]]

The values associated with the Scene up at the top are driven from the animation. The time cursor is sitting at 0:00 where the default values have been set. So these values are reflected as the current values of the attributes of the single Light instance. If we move the time cursor forward, those values won't change since we haven't created any Events on the timeline. So let's do that now.

We move the time cursor forward to, let's say, 7 sec and increase the Intensity value to 10. Intensity runs on a scale from 1 to 10 in this application. At the current time slice, we see that the intensity value of the Light instance is 10.

[[images/bridge-subsystem/tn-1-50.png]]

Now we move the time cursor back to 4 seconds and we see that the Actor's Intensity value has been interpolated to an intermediate value of `7.86`. Again, the values at the current time are reflected back into the application domain.

[[images/bridge-subsystem/tn-1-60.png]]

### Mapping the components across the bridge

That's the example, now let's consider what sort of mappings are required to enable the bridge between our two domains.

First let's define a few terms and start building our bridging model.

Bridging essentially maps metamodel elements such as class, attribute, state, etc in one domain to corresponding elements in another domain across a Bridge.

A Bridge is simply a dependence between one Domain playing the role of a Client Domain and the other a Service Domain.

A Bridge Element is some metamodel element that participates in a Bridge for some mapping purpose. So a rough model sketch looks like this:

[[images/bridge-subsystem/tn-1-70.png]]

This model says that a metamodel element that can possibly be mapped across a Bridge is a Bridge Element. If that Bridge Element is actually mapped, it defines a Join Point on either the client or service side of the Bridge. A Client Facing Join Point (on the service side) represents one or more Service Facing Join Points (on the client side).

That mapping, by the way, is associated with some specific purpose indicated by a marking. In our example, we mark certain classes in the Scene Application client to be represented as instances of Actor Type in the Animation service domain. The purpose of this is to register known animatable entities, so we'll call it the animatable entity marking. We say "marking" since we can imagine marking a subset of classes in the Scene Application domain as animatable entities.

## Class to Instance

Our first mapping is from those classes in the application domain that are to be animated. We want to create an instance for each in the `Actor Type` class.

Specifically, we want each class name of a marked class (Animatable Entity marking) in the Scene Application domain (client) to be a value of Actor Type.Name attribute for some instance of the Actor Type class.

Now there is no metamodel element for a class name, but we do have [[Class]], and that provides Class.Name, so that's the Bridge Element of interest on the client side.

On the service side we are interested in Actor Type.Name which happens to be an identifier. This is no coincidence, it has to be an identifier, otherwise we don't guarantee a separate instance per class in the client. The most specific Bridge Element would actually be [[Identifier Attribute]]. Since we don't want to map the Class.Name to multiple Identifier Attributes, we won't use Identifier. It's one specific Identifier Attribute that we need to target, and it really needs to also be the whole Identifier, i.e. a single attribute identifier.

Our tables then would look like this:


[[images/bridge-subsystem/tn-1-80.png]]

The marking process prior to system assembly will populate the Join Point and, most importantly, the Service Facing Join Point class. This provides all information to generate these combined half tables, by performing joins on the Bridge Element subclasses using the BE ID's.

[[images/bridge-subsystem/tn-1-90.png]]

This is all the information the model compiler needs from the modeler to build the class to instance mapping. Specifically, the analyst names a marking, chooses the two Bridge Element subclass to map and instantiates the Join Point super and subclasses. In practice, the marking facility should be able to perform the population of the Join Point classes automatically.

How is this information used? We need to think about whether something happens at runtime or during system assembly. In the latter case, we need to generate an initial population in the service domain before that domain is compiled. And this is what we want to do with our example.

Some feature triggered at assembly time must take the Service Facing Join Point population (or the joined half tables) as input and then create an initial instance population for the Actor Type class.

But we also need to generate an initial population of the Parameter instances, each referencing an instance of Actor Type, so let's see what's required to get that accomplished. In fact, let's consider all the mappings we will need to create an instance of Parameter.

[[images/bridge-subsystem/tn-1-100.png]]

Hmm, there's a lot of work to do, so let's simplify a bit and focus on a simplified Parameter instance with nothing more than the Name and `Actor type` attribute values set. Then we'll see what we can do about the rest.

## Attribute to Instance

To have an Attribute in the client represented as an instance in the service, we need to Attribute and Identifier Attribute Bridge Elements. Each animatable attribute in the client domain, is mapped to the Parameter.Name identifier attribute. That's all the information we need to figure out what name value to use for each instance of Parameter.

Here are the populated tables:

[[images/bridge-subsystem/tn-1-110.png]]

And the result of joining on the Bridge Entity ID's give us:

[[images/bridge-subsystem/tn-1-120.png]]

The `Actor type` referential attribute matches the name of the class defining the animatable attribute.

Here we are mapping a class name to an attribute name. Here are the mapping tables for that:

[[images/bridge-subsystem/tn-1-130.png]]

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





