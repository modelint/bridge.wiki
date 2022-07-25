For our purposes, a system represents a coordinated set of Models dependent on one another to some extent. To enable these dependencies, various interfaces and correspondences among internal components of each Model are specified. Taken as a whole these elements can be woven together by hand or with automation to yield a coherent functioning software system.

So, by "System" we mean a system of models with the intent of specifying a deployable software system in some form (package, library, service, file, etc).

In the Shlaer-Mellor method, a System is represented visually as a domain diagram.

We are not really in the business of specifying and building more than a single System at a time. Even that scope often proves to be quite a challenge! So only one instance of System exists at a time and it is represented by the population of all the other classes in this domain. And this instance exists merely to let us give our System a name and to clarify that we are, in fact, building a System, and not a bunch of disjoint Models with no collective purpose.

### Identifiers
1. Name

### Attributes
#### Name

This can be any value that describes or identifies a System.

**Type:** System Name, based on String