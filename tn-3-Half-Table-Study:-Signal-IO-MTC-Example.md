_mint.bridge.tn.3 / Leon Starr / Version 0.4.0 / 22-7-24_

Chapter eight of [\[MTC\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#mtc-models-to-code-leon-starr-andrew-mangogna-stephen-mellor) examines bridging necessary to support the auto lubrication example. In this note we will re-examine some of that bridging in the context of our bridge domain work.

### Turning things on and off

In our Lubrication client domain we have an Injector class and we need to command the start and stop of injection for
each injector via the Signal IO (SIO) service domain. There are a couple of ways that we could do this. In the book, we
invoke a `Start injecting` or `Stop` EE operation on an SIO EE. This, in turn, is mapped to an EE defined in the SIO
domain. Another possibility would be to dispense with the start/stop EE operations on the client side and simply map
certain Injector states such that entry into those states would implicitly start or stop injection. There are merits and
disadvantages to the second approach, so we will consider it later and stick to the first idea.

Instead of defining an SIO external entity in the client domain, we will use the class proxy approach defined
in [\[EE\]](https://github.com/modelint/shlaer-mellor-metamodel/wiki/Resources#ee-notes-on-external-entities-in-xuml-organizing-and-understanding-bridging)
and define an INJECTOR EE instead. The start and stop operations will be considered EE egress operations. We must then
map them to some element or elements in the SIO domain.


[[images/tn-3-10.png]]

The relevant Metaclasses are EE Operation and Mapped Parameter Value as shown:

[[images/tn-3-15.png]]

As usual, the modeler is responsible for selecting the Join Points and mapping them. The values are 
type selector operations which, in this case, are defined on the Boolean type.

[[images/tn-3-20.png]]

But we're not done yet since an invocation of either of the client's EE operations must map from the associated Injector
instance to some instance of IO Point. We know the value to write to an IO Point, but we need to know which IO Point to
write! This means that we need a class to class mapping as described in [tn10](https://github.com/modelint/bridge/wiki/tn-10-Class-to-Class-Marking).

We can just extend our existing tables to include this mapping as shown:

[[images/tn-3-30.png]]

### Start and Stop Monitoring

We are going to recast this example similarly. In [MTC] A `Start monitoring` a signal to an EE in the client is mapped
to an event specification in the service and instances of Injector in the client are mapped to instances
of `Conversion Group` in the service.

Instead, we add an EE for the SIO `Conversion Group` class named CGROUP. And then, instead of mapping signals to event
specifications as we did in [MTC], we simply map EE operations together on both sides.

We'll first need to ensure that instances of Injector in the LUBE domain are mapped to instances of `Conversion Group`
in the SIO domain. This is our standard class to class mapping, but with an added twist.

The Ingress EE Operations on the server (SIO) side each send an event to `me` (self). This would be an instance of 
the `Conversion Group` class since CGROUP is a proxy for that class. The specific instance is determined by the 
instance correlation table managed by the MX domain. This correlation is a result of the `Injector-to-Conversion 
Group` class to class mapping.

MX knows to consult this table since the EE's are wired from the INJECTOR EE to the CGROUP EE and there is a mapping 
defined between the related classes.

Here are the update mappings:

[[images/tn-3-40.png]]

And here is a visualization of the resulting Egress and Ingress EE Operations. Each Ingress EE Operation executes an 
activity containing a single event signal action.

[[images/tn-3-50.png]]

### Update pressure

In this example, we have a single attribute Injector.Pressure in the client domain that maps to the Continuous Input Point.Value attribute in the service domain. The Continuous Input instance reads a raw input value, applies its related Point Scaling instance to yield a refined value.

We want to ensure that when the client reads Inject.Pressure it gets the current value read by the Continous Input Point. And we want to do this seemlessly. The client domain should simply read its own attribute and always get the Continuous Input Point value wiithout making any explicit call to the SIO domain.

Here we need to map a one or more client attributes to the same attribute in the service domain. We did something similar in tn1 with the Animation example. Here are the attribute to attribute join points:

[[images/tn-3-60.png]]

We're not quite there yet. We want to ensure that any read action on an attribute participating in the `sensor` 
Marking in the LUBE domain triggers a corresponding read action in the SIO domain. In fact, we have only one such 
attribute, `Injector.Pressure`, but we can certainly conceive of more.

The way we make this work is to map the `_read` Model Operation on both sides. Here's how we do it:

[[images/tn-3-70.png]]

The Marking instance is the key to making all this work. We don't need to specify a separate map for each `_read` on each 
client attribute to the `_read` on the `Continuous Input Point.Value`.