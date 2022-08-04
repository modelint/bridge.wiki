_mint.bridge.tn.20 / Leon Starr / Version 0.1.3 / 22-8-3 in progress_

Our goal, as modelers, is to specify a complete software system. Here we define the term [[System]] as the broadest 
scope of our modeling effort. Individual models may be essential components of our project, but the THING we deliver 
is a fully functioning System running on a particular platform.

In the Shlaer-Mellor Executable UML (xUML) methodology, a System is defined as a set of both modeled and non-modeled 
[Domain]()s integrated with one another across a number of Bridges.

A [[Bridge]], in xUML, establishes a dependency such that one domain, playing a client role, requires certain 
capabilities to be supplied by a separate domain playing a service role.

Historically, within the Shlaer-Mellor community, the specific method by which the content of a Bridge is specified 
has been vague and informal.

It has always been assumed that the modeler must specify which requirements are to be imposed by a client and which
requirements are satsified by a service. And it has been understood that it is not the modeler's responsibility to 
specify the implementation of any particular Bridge. But, historically, there has been no systematic, platform and tool 
independent process defined for how exactly to thread this needle. What exactly must the modeler specify and what 
exaclty is left to the ingenuity of the programmers or model execution architecture?

This technical note, along with the supporting models and notes in this wiki, attempts to fill this gap.

### Elevator UI bridging example

Let's start with an example of a bridging problem.

In the [Elevator Case Study](https://github.com/modelint/elevator/wiki) an instance of Cabin in the Elevator 
Management domain enters its MOVING state. This domain plays the role of client since it assumes that there is an 
administrative GUI represented by a UI domain. This domain plays the role of service since it provides the 
capability to display the overall status of a building's elevator system to an administrative user. Within this 
domain is an Animated Icon entity that we can use to represent the cabin's current movement and status.

There is then a bridge from the Elevator Management client to the UI service.

In the context of this bridge, for a given instance of Cabin on the client side, we would like a corresponding 
instance of Animated Icon on the service side to turn blue whenever the cabin instance enters its MOVING state.

[[images/tn-20/tn-20-10.png]]

The modeler must specify a correlation between the Cabin and Animated Icon instances. For each instance of
Cabin there must always be a corresponding instance of Animated Icon. The identifier of Cabin is `Cabin.Shaft`, and
let's say we have Cabin instances `S1`, `S2`, and `S3` in our example. In this system, Cabin instances are not
dynamically created and deleted at run-time so they can be pre-populated.

The corresponding Animated Icon instances are `I312`, `I97`, and `I264`.

The `Animated Icon.Color` attribute takes on values defined by the `RGB Color` type. Our desired blue color has the 
value: `#3399FF`.

We would then like to associate the MOVING state of the Cabin lifecycle state machine with this color value.

We also need to somehow correlate the occurrence of a state entry of a specific instance of Cabin with an update of 
the `Animated Icon.Color` attribute of the corresponding Animated Icon instance.

Our challenge is to specify this bridging scenario so that the MX (model execution) domain has enough information 
to supply and maintain the required bindings in the implementation. We want the modeler to provide an 
unambiguous specification that does not prescribe any particular implementation. At the same time, the modeler 
should not festoon their models with adornments that distract from the essential system specification.

Easier said than done.

Let's start by examining a typical solution to this problem, consider its shortcomings, and then
see if we can work our way toward something better.

### Solution 1: Explicit bridging

The correspondence between Cabin and Animated Icon instances can be managed by prepopulating each domain with a set 
of instances and then associating a `Cabin.Shaft` value with its corresponding `Animated Icon.ID` value. One 
way of specifying this is to add a `_clientid` attribute to Animated Icon and set the values appropriately in the 
initial population. The advantage to managing the correlation on the service side is that it makes it easier to 
support multiple clients if the need arises. (The underscore indicates that this is a special bridging attribute).

On the client side we create an external entity (EE) as a proxy for the UI domain, let's call it `UI`.

Then we define an external entity operation on that EE and name it `Cabin moving( shaft : Shaft ID )`

And we'll add an action to the MOVING state activity that calls this operation. In Scrall we would write:

    UI.Cabin moving( shaft )

_Scrall note: Here the local instance's Shaft attribute value is supplied. Scrall requires no `self.` qualification 
and, since the parameter name matches the attribute name (case insignificant), you don't need to write `shaft : Shaft`._

On the service side, the UI domain supplies a domain operation `ELEV Cabin moving( Shaft: Shaft ID )`. It has an 
associated activity as follows:

    ai .= Animated Icon( _clientid : in.shaft ) // Select the corresponding icon instance reference
    UI.Change icon color( icon : ai, color : RBB Color[#3399FF] )

_Scrall note: Literal values are not supported in Scrall, so you need to use a type selector operation using `[]`
brackets to obtain a specific value, color in our case._

The call to a local UI external entity makes it possible to define a client independent model level interface. There 
the UI external entity operation is defined as follows:

    in.icon.Color = in.color

_Scrall note: The incoming `ai` value is an instance reference whose `Color` attribute is set to the incoming color 
value._

[[images/tn-20/tn-20-20.png]]

There are few common variations on this scheme.

You might, for example, prefer to invoke a method defined on the Animated Icon class instead of setting the color 
directly in the domain operation or the UI external entity.

Since we assume a fixed population, we aren't validating the Animated Icon instance upon selection.

### Solution 1: Review

This approach gets the job done with numerous shortcomings:

* It specifies the implementation
* It adds clutter to the models
* It's ad hoc--the solution is handcrafted to a specific case.
* It is procedural rather than declarative
* It is partially tool dependent

Let's take these one by one.

#### Fault: Specifying the implementation
The choice of how to map Cabin and Animated Icon instances should be left to the implementation. The modeler need 
only specify that the two classes are mapped such that each instance of Cabin is represented by an associated 
instance of Animated Icon should be sufficient. We can leave it to the MX domain to provide structures for the 
correlation.

We're also telling the implementation that we need a domain operation, that it needs to call an ee operation or a 
method and so forth. Again, we should leave all this up to the implementation. The modeler should instead focus on 
specifying what must correspond to what.

#### Fault: Model clutter
The MX domain knows when an instance of Cabin enters its MOVING state. So why do we need to specify an action in 
that state? Can't we just let the MX domain know that this state is special and that it triggers a specific activity 
elsewhwere?

Looking at only one bridging scenario, the EE operation and domain operation may not seem like much work. But there 
will be many interfaces across domains and they all need to be kept consistent. This can be a lot for work and is 
prone to accidental inconsistencies and errors.

#### Fault: It's ad hoc
This bridge was sculpted for a specific purpose. While we might cut and paste a bit to suit a similar scenario, we 
will still write the domain operation activity differently. This process is error-prone, time-consuming and 
it makes it difficult to devise an efficient code generation solution.

#### Fault: Procedural rather than declarative
The entire solution involves actions and operations chained together. In some tool environments even the populated 
elements are defined with a series of create actions. Such procedural solutions are prone to error, require 
excessive action language, and lead to excess run-time code. We would like a solution that necessitates as
few actions and operations as possible.

#### Fault: Tool specific solution

One or more aspects of the bridging solution may be specific to the chosen modeling tool. The mechanism for wiring 
the EE Operation to the Domain Operation might be handled specially depending on what platform you use to build your 
models.

### Solution 2: Systematic implicit bridging 

The proposal is to devise a systematic, tool independent solution for specifying bridges that addressess all the 
faults with Solution 1. Also we prefer not to alter the Shlaer-Mellor modeling methodology in the process.

Before diving into theory, formalization, and extensibility to other scenarios, let's just apply the proposed 
solution to our one example and then we can explore the underlying mechanisms afterward.

We first introduce the concept of a [[Bridgeable Element]]. This is some metamodel component that can participate in a
Bridge. A class, a state, an attribute, an EE operation are all examples of Bridgeable Elements. In other words, a 
Bridgeable Element is an instance of some class in the Shlaer-Mellor metamodel. Not every metamodel class is a good
candidate for a Bridgeable Element, but many are. We also introduce the
concept of a [[Marking]]. A Marking characterizes a specific bridging scenario. Let's name our Marking `cabin color`. 
As we will see, Marking provides essential context so that both the modeler and the Model Execution (MX) domain can 
populate and maintain a variety of bridging scenarios.

To specify the correspondence between instances of Cabin and instances of Animated Icon, we must tell our MX domain 
that we need a class to class mapping. In other words, we would like to take an instance of the metamodel `Class` class
named `Class[ Name: Cabin, Domain: ELEV ]` and another instance of the same `Class` class named `Class[ 
Name: Animated Icon, Domain: UI ]`. We specify the correlation by associating each with our Marking and, in so doing,
we create two [[Join Point]]s. One is a [[Service Facing Join Point]] (SF Join Point) and the other is a [[Client 
Facing 
Join Point]] (CF Join Point). The rule is that an SF Facing Join Point is represented by exactly one CF Join Point and 
a CF Join Point represents one or more SF Join Points.

When an SF and a CF Join Point pair are wired together, we have a [[Mapping]] illustrated by the following table:

[[images/tn-20/tn-20-50.png]]

For a class-class mapping, the MX domain must correlate instances of each class using an identifier of each class. 
While the modeler is not responsible for specifying how this is done, the modeler will need to specify the initial 
correlated instance populations since, in our example, the instances are not created and deleted at runtime. This 
means that the MX domain is responsible for providing an empty struture, preferably a table like the one shown below, 
that can be filled in by the modeler.

[[images/tn-20/tn-20-60.png]]

We'll define both an EE and an EE Operation on the UI service using the system defined in
[Andrew's EE paper](https://github.com/modelint/bridge/wiki/Resources).
In this system we define the EE as a proxy for the Animated Icon class and we'll name it `ANIM ICON`.
On that EE, we define our operation as folows:
`ANIM ICON.Change icon color( color : RGB Color ] )` There is no need for an Icon ID parameter since our EE 
is a proxy for the Animated Icon class and is assumed to have the necessary instance reference available.

This gives us the following Bridgeable Entity that we can set up as a Join Point:
`EE Operation[ Name: Change color, EE: ANIM ICON, Domain:UI ]`.

And here's the activity associated with this EE operation:

    Color = in.Color

_Scrall note: 'in' is a keyword for in input parameter, Color in this case. There is no need to refer to `self` 
since the default assumption is that the symbol on the LHS (left-hand side) of the assignment is an attribute of the 
local instance._

Okay, we've got everything we need on the service side.

[[images/tn-20/tn-20-70.png]]

To specify that entry into the MOVING state triggers the color change EE operation, we need to introduce the concept of 
Metaclass Nouns and Verbs. Metaclasses like `class` , `state`, `attribute` and such are Noun Metaclasses. Metaclasses like
`create`, `delete`, `state entry`, and `update` are Verb Metaclasses. As we will see, Verb Metaclasses are the key to
implicit bridging.

We will wire the `enter` Bridgeable Element as a Service Facing Join Point with a Client Facing Join Point
representing our color changing EE Operation.

Wait! How does the MX domain know that the <enter> Verb applies to that particular state, `MOVING`? That's the magic 
of the Marking. We must define a Marking in such a way that there is no ambiguity. Only one <enter> state 
combination is allowed. With two states, you would need to define two separate Markings.

To map our state to the desired color, we wire `State[ Name: MOVING, Class: Cabin, Domain: ELEV` ] to the `Parameter`
Join Point.

Here is an illustration of all components of our Marking:

[[images/tn-20/tn-20-85.png]]

Here's a summary of what the modeler has specified:

1. Cabin and Animated Icon instances are correlated using an identifier from each
2. Upon entry into the MOVING state, invoke the ANIM ICON Change icon color operation
3. The MOVING state defines a corresponding value for the color parameter of that operation
4. The modeler expects to supply correlated identifier values for the class-class mapping
5. The modeler expects to supply a value for the state-parameter mapping
6. The modeler expects the MX domain to generate tables or alternate structures for items 4 and 5


Before taking a deep dive into the theory and model supporting solution as well as its extensibility to other 
briding scenarios, let's consider how it stacks up to Solution 1 with respect to our cabin color example.

### Implementation independence
* The correlation structures are generated by the MX domain as it sees fit
* By removing the explicit `Cabin moving` action, the Animated Icon instance lookup, and the extraneous domain operation, and the special attribute in the Animated Icon class, the MX is free to choose its own implementation

### Model clutter reduced
* There is no longer any action required in the MOVING state.
* Only one EE Operation is required and that operation requires only a single action.
* There is no need for a special correlation attributed in the Animated Icon class

### Systmatic specification
The concept of extracting metamodel nouns and verbs as Bridgeble Entities makes it possible to anticipate a wide 
variety of bridging scenarios and define appropriate solutions for each. A modeler would then choose the 
appropriate mapping and specify it the same way every time. While there are many possible mappings, in practice, a 
few, such as the class-class mapping, are relatively common.

### Declarative specification
Solution two is primarily declarative rather than procedural.

### Tool independent
Since we have a complete model of bridging defined, there is no tool magic necessary to define Markings and bind Join 
Points across a Bridge. That said, there is lots of room for tool support to make it easy to fill in tables, 
draw or select connections and such.

## The Bridge Domain

Solution 2 proposes that bridge specification is not a subsystem within the Shlaer-Mellor Metamodel. The
Shlaer-Mellor metamodel describes how to specify the content of domains as well as the client-service dependency among
them. But the metamodel stops short of specifying the bridging mechanics. For the usual modeling reasons, it turns out 
that bridge specification is best handled in its own domain.

We'll work our way through the concepts here, but if you are impatient, you may want to read the
[Bridge Subsystem Class Diagram](https://github.com/modelint/bridge/blob/main/models/bridge-subsystem-cd.pdf) and associated wiki descriptions directly.

We start with the idea that a subset of the classes found in the Shlaer-Mellor metamodel are selected as Bridgeable 
Element candidates. The classes class, state, attribute, for example, are such candidates. We then populate them 
into the Metaclass class in our Bridge Specification domain. We think of these as Metaclass Nouns. There are also 
Metaclass Verbs such as <create>, <delete>, <update>, <enter> and do forth. Note that a Verb only applies to dertain 
Nouns. The <create> and <delete> Verbs are only relevant to the Class nound as they represent the creation and 
deletion of instances. The <update> Verb is relevant only to the attribute Noun.

Here is a population of the Bridge Domain for some commonly useful metamodel classes. Only a subset of these 
instances are relevant to our example. We will normally populate these tables with all potentially bridgeable 
metamodel components.

[[images/tn-20/tn-20-100.png]]

Note that the Verbs don't necessarily correspond to metamodel classes, but they should correspond to some features 
of the metamodel.

Now lets focus on the instances of a populated metamodel rather than the metamodel structure itself. imagine a metamodel
populated with data representing one or more models such as the Elevator Management and UI domains in our example. 
Here we obtain our Bridgeable Element instances.

Here is the section of the Bridge domain that models the metamodel information.

[[images/tn-20/tn-20-105.png]]

Just as we have Noun and Verb Metaclasses, our instances are Noun and Verb Elements making up our total population 
of Bridgeble Elements as shown:

[[images/tn-20/tn-20-110.png]]

From here on in we'll only show the instances relevant to our example. We should populate the full set of available 
Bridgeable Elements (every class, attribute, state, etc) in a given domain so that they are available for 
consideration while constructing our bridge specifications. So remember that the population of Bridgeable Element 
will normally be proportional to the size and complexity of your domain.

The Bridgeable Element (BE) ID's are locally unique to each Model. We use the term Model in the Bridge Specification 
domain to represent the metamodel concept of a Shlaer-Mellor domain. This ID scheme solves the problem of dealing 
with single and multiple attribute identifiers in the metamodel as implied by the `Noun Element.Description` attribute. 
But the description is just that, an informal description that makes it easier to interpret the instances. The MX 
domain doesn't really need it.

As you may have observed by now, we populate the Bridge Specification domain with the exact same system we are 
describing. Bridge Specification and the Shlaer-Mellor metamodel domains are just... Models. So there's a bit 
of recursion going on here. We mark the metamodel and use it to populate the Bridge Specification Domain.
So there is a classes-class mapping from Metamodel instances to Bridgeable Element instances. It is similar to the 
mechanism we are using to map Cabin and Animated Icon instances.

Here is the corresponding section of the class diagram:

[[images/tn-20/tn-20-120.png]]

Now let's populate our Marking, Join Points, and Mapping classes.

[[images/tn-20/tn-20-130.png]]

And here is the relevant class model section:

[[images/tn-20/tn-20-140.png]]

The MX domain has enough information to generate the following tables which must be filled in by the modeler or
subject-matter expert.

[[images/tn-20/tn-20-135.png]]
