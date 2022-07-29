_mint.bridge.tn.20 / Leon Starr / Version 0.1.0 / 22-7-29 in progress_

As modelers, our goal is to deliver a complete software system. As such, we define the term [[System]] as the broadest 
scope of our modeling effort. Individual models may be essential components of our project, but the THING we deliver 
is a fully functioning System running on particular platform.

In the Shlaer-Mellor Executable UML (xUML) methodology, a System is defined as a set of both modeled and non-modeled 
[Domain]()s integrated with one another across a number of Bridges.

A [[Bridge]], in xUML, establishes a dependency such that one domain, playing a client role, requires certain 
capabilities to be supplied by a separate domain playing a service role.

Historically, within the Shlaer-Mellor community, the specific method by which the content of a Bridge is specified 
has been vague and informal.

Now, it has always been assumed that the modeler must specify which requirements are to be imposed by a client and which
requirements are satsified by a service. And it has been understood that it is not the modeler's responsibility to 
specify the implementation of any particular Bridge. But, historically, there has been no systematic, platform and tool 
independent process defined for how exactly to thread this needle. What exactly must the modeler specify and what 
exaclty is left to the ingenuity of the programmers or model execution architecture?