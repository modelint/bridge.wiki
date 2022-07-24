_mint.bridge.tn.1 / Leon Starr / Version 0.3.2 / 22-7-23_

This note explores the concepts first defined in Sally
Shlaer's [\[BB94\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#bb94-building-bridges-a-preliminary-report)
to some real world as well as contrived modeling examples.

The goal is to discover the _minimum_ amount of information that the analyst/modeler must supply to define the required
mappings from model elements of a client domain to corresponding model elements of a service domain. Implicit (
declarative) mappings are preferred over explicit (procedural) mappings.

Consider an instance of elevator cabin in the elevator management domain (client) entering the state `MOVING` and a
corresponding icon instance in the user interface domain (service) simultaneously changing its color to orange. We
prefer not to require that the model provide actions to explicitly look up the icon identifier and trigger the color
change. Instead, the cabin simply enters its state and goes about its business with no explicit announcement.

The modeler does, however, need to specify that the cabin and icon are classes are counterparts and that certain states
are mapped to certain color values. The MX (model execution) architecture is then free to supply whatever mechanisms are
necessary to enable these mappings in an implementation. We don't want the modeler specifying implementation, but we
also don't want the modeler to leave out key information about the application.

The purpose of this and subsequent studies exploring different examples is to figure out how to thread that needle
systematically. We don't want the modeler to rig up an ad hoc specification for each desired mapping. Instead, we want
to get ahead of the problem and define a wide variety, if not complete, set of implicit bridge options so that the
modeler simply chooses from a set of options and fills in some systematically composed tables. Future tooling could then
automate the process to make it even easier by supplying a visual marking and mapping facility.

---

We'll address the elevator application and other examples in subsequent tech notes.

In this note we begin with an animation system example. In this example, the application domain defines a virtual
theatre stage where various objects with animatable properties can be positioned. A light source class, for example,
might have attributes such as color temperature and intensity. A shape class could have its size and texture changed. A
camera class might have a focus and zoom setting. Numerous other attributes exist, but this should be enough for our
exercise.

The Scene Application domain defines the kinds of things that can be placed on the stage, their properties, and their
various structural relationships, filters affixed to a camera, for example. The Scene Application will take on the role
of a client domain with respect to an Animation domain playing the service role.

The Animation domain views the world as a big set of parameters, a timeline and a series of events in time where values
are specified (not to be confused with model events). This domain doesn't know anything about the purpose or structural
relationships between a light, camera, and a shape. This domain just sees independent property values varying over time.
For all it cares, those properties could represent parameters in medical instrumentation. Here we see the two domains
and a client service relationship.

[[images/tn-1-10.png]]

Now let's take a look at an excerpt of the Animation domain's class diagram:

[[images/tn-1-20.png]]

And here are a few classes in the Scene Application having one or more attributes each that can be animated:

[[images/tn-1-30.png]]

Now let's see how a given use case would work across both of these domains.

A user creates a new animation. It's going to be very simple. It will consist of a single instance of Light (in the
application domain), a single instance of Camera and two instances of Shape. The identifiers of each are `H2-S3` for the
Light instance, `CAM1-STG3` for the Camera instance and `S1` and `S2` for the two Shape instances.

We create these instances primarily in the Scene Application. You can imagine a user interface that lets us create
instances putting them in various locations on a stage. Now we haven't shown x,y,z locations, stages, and so forth in
our application excerpt since all we care about are a very small subset of animatable attributes and we're ignoring the
structural rules that would be enforced in the Scene Application, like how many filters you can put on a Camera, etc.

We say 'primarily' since the Animation domain does get a bit involved. Let's take a look at things from the
perspective of that service domain.

A movie consists of some number of Actors each having one or more Parameters. The values of these Parameters change over
the course of the movie. Consider just one Actor and one Parameter in a movie. Let's say the Actor corresponds to some
instance of Light in the Scene Application. That Actor would be associated with two Parameters, Intensity and Color.
Each of these Parameters corresponds to an attribute value of some instance of the Light class in the application.

When a new instance of Actor is created, it creates an Event for each of its Parameters at time zero in the Movie. A
default value is set for each based on its Parameter Type. Doing nothing else, the Actor will hold these same values for
the duration of the movie. Let's assume our movie runs for 10 seconds.

[[images/tn-1-40.png]]

The values associated with the Scene up at the top are driven from the animation. The time cursor is sitting at 0:00
where the default values have been set. So these values are reflected as the current values of the attributes of the
single Light instance. If we move the time cursor forward, those values won't change since we haven't created any Events
on the timeline. So let's do that now.

We move the time cursor forward to, let's say, 7 sec and increase the Intensity value to 10. Intensity runs on a scale
from 1 to 10 in this application. At the current time slice, we see that the intensity value of the Light instance is 10.

[[images/tn-1-50.png]]

Now we move the time cursor back to 4 seconds and we see that the Actor's Intensity value has been interpolated to an
intermediate value of `7.86`. Again, the values at the current time are reflected back into the application domain.

[[images/tn-1-60.png]]

So that's our animation case study example. We will explore how the mappings can be specified in additional technical
notes.